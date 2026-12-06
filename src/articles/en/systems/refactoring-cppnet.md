---
seoTitle: "Refactoring CppNet: Four-Layer Decoupling, Dropping IOCP, and Lock-Free Threading"
description: "Notes on refactoring CppNet from three layers to four: introducing a dedicated dispatcher and hierarchical timing wheel, replacing global locks with thread-local maps, why Windows moved from IOCP to wepoll, and thundering-herd trade-offs."
---

# Refactoring CppNet

> Refactoring is how systems — and engineers — level up. — A Staff Engineer

## Background

Back in 2019, I wrote [What a C++ Network Library Actually Does: CppNet](/en/articles/cppnet-networking-library/) to walk through CppNet's initial design. Coming back to that codebase a couple of years later, the structural flaws were impossible to ignore, so I set aside time to rewrite the library from the ground up. This post covers what changed and why.

The problem hasn't changed, but the engineer solving it has. The library does the same job as before, yet almost nothing about how it is put together looks the same. After the rewrite, components talk exclusively through abstract interfaces — each module knows only the interface, never the concrete implementation behind it. I also added a `kqueue` backend to bring official macOS support.

---

## Before vs. After the Refactor

### Before

To save you from digging through old commits, here is how the original codebase was structured.

It had three broad layers:

- **Bottom layer — `action` (event driver)**: Wrapped `epoll` and `IOCP`, while also moonlighting as the manager for all timers and cross-thread I/O tasks. Passing the next timer deadline into the event loop's blocking wait is standard practice, of course, but pushing timer instance management all the way down into `action` violated single responsibility outright. Looking back, that was simply wrong — almost laughable.
- **Middle layer — `sessions` (session management)**: Owned socket lifecycles and actual data reads/writes. Because sockets were managed with smart pointers, this layer kept a single global `map` holding every active socket, forcing every lookup and update to take a lock.
- Even worse was how event contexts were passed to the OS. Every `event` was also wrapped in a smart pointer. Because platform event APIs only give you a raw `void*` user-data slot (`epoll_event` on Linux, `OVERLAPPED` on Windows), the original code took the address of the smart pointer itself and stuffed that into `void*`. That forced every function down the chain to pass smart pointers by reference, which broke polymorphic conversions on pass-by-value. Again — wrong, and painful to look back on.
- **Top layer — `interface`**: The public API surface exposed to callers, which held up fine.

```text
+------------------+
|    interface     |
+------------------+
|     sessions     |
+------------------+
|      action      |
+------------------+
```

### After

The refactored architecture splits cleanly into four layers:

- **Bottom layer — `action` (event driver)**: Now kept razor-thin, focused strictly on OS event-notification primitives — `wepoll` on Windows (more on why `IOCP` was dropped below), `kqueue` on macOS, and `epoll` on Linux. Timers are completely gone from `action`; the timeout for each wait call is handed down from above.
- **New layer — `dispatcher`**: Sits above `action` and coordinates three responsibilities:
  1. **Driving `action`**: Running whichever platform event driver sits behind the abstract interface;
  2. **Driving `timer`**: Timers are rebuilt as a hierarchical timing wheel; on every loop tick, the dispatcher computes the timeout until the next timer fires and passes it to `action`;
  3. **Driving `task`**: Each `dispatcher` runs on its own dedicated thread with zero locks on local state; cross-thread interactions are marshaled as `task`s posted onto the target dispatcher's thread.
- **Above `dispatcher` — `sessions` (session management)**: Sockets still live in a `map`, except the map is now thread-local (TLS). Each thread maintains its own independent map, eliminating lock contention completely; once created, a socket stays pinned to a single thread for its entire lifetime. Each socket's `event` is now a raw pointer allocated from a memory pool, fitting naturally into the OS `void*` context slot.
- **Top layer — `interface`**: Still the public API layer.

```text
+------------------+
|    interface     |
+------------------+
|     sessions     |
+------------------+
|    dispatcher    |
+------------------+
|      action      |
+------------------+
```

---

## Key Design Decisions

### Why Drop IOCP on Windows?

Everyone knows `IOCP` is the fastest event model on Windows. The trouble starts the moment you try to squeeze `IOCP`, `epoll`, and `kqueue` under one cross-platform abstraction. Clean cross-platform design factors out what platforms share and isolates what differs behind thin seams; the wider the semantic gap, the more indirection you have to pile on to hide it — eventually eating away the very performance you wanted. When portability and peak Windows-only throughput collided, I chose portability.

Beyond that high-level principle, three concrete roadblocks sealed the decision:

1. **No thread affinity for sockets**: What fundamentally separates `IOCP` from `epoll` and `kqueue` is that `IOCP` takes over thread scheduling. You create a single completion port, bind all I/O to it, and park every worker thread on `GetQueuedCompletionStatus`. When an event completes, Windows decides which thread wakes up. You cannot pin a socket to one thread — it might read on thread A and write on thread B — dragging you right back to a global locked socket `map`.
2. **No way to wake a specific thread**: When external code needs to wake an I/O thread, `PostQueuedCompletionStatus` wakes *a* thread blocked on `GetQueuedCompletionStatus`, not *the* thread you need. Because you cannot target a specific thread, timers cannot stay thread-local either — forcing yet another centralized, lock-protected timer structure.
3. **A mismatch in abstraction granularity**: The gap between `IOCP` and `epoll`/`kqueue` goes deeper than Proactor vs. Reactor. `epoll` and `kqueue` track **socket-level readiness** (readable or writable at a given moment), whereas `IOCP` tracks **individual I/O operations** one level lower. On `IOCP`, a single socket can legitimately have multiple concurrent reads or writes in flight at once. That breaks the "one persistent `event` per socket" design and forces allocating a fresh `event` from the pool on every single read or write (my earlier attempt is still preserved on the `windows_iocp` branch).

### How to Handle the Thundering Herd

For a multi-threaded server accepting connections, there are three classic approaches to the thundering-herd problem:

1. **Single listening socket + user-space mutex**: The Nginx approach — synchronize in user space so only one thread registers the listening socket in its `action` at a time.
2. **Port reuse (`SO_REUSEPORT`)**: Create multiple listening sockets bound to the same address and port and let the kernel distribute incoming connections across threads.
3. **`EPOLLEXCLUSIVE`**: An `epoll`-specific flag that instructs the kernel to wake only one waiting thread per event.

The Nginx-style lock is famous, yet in multi-threaded servers it often leads to skewed load — real production threads handle high per-thread concurrency, rendering Nginx's classic 7/8 connection-limit heuristic largely ineffective and leaving only a handful of threads busy under moderate load. `SO_REUSEPORT` eliminates the thundering herd cleanly, though each listening socket maintains its own independent SYN and accept queues; if a worker *process* crashes, connections queued on its socket are dropped (less of an issue in a multi-threaded server, where a thread crash takes down the whole process anyway). `EPOLLEXCLUSIVE` is Linux-only (kernel 4.5+), and in my benchmarks it actually outperformed `SO_REUSEPORT` by a noticeable margin — a difference worth digging into further.

To verify which combinations of `SO_REUSEPORT`, `EPOLLEXCLUSIVE`, listening socket counts, and `epoll` instances actually eliminate the thundering herd, I ran a small test suite across every permutation (`epoll_with_multithread`):

| `EPOLLEXCLUSIVE` | `SO_REUSEPORT` | Listen Sockets | `epoll` Handles | Threads | Thundering Herd Eliminated |
| :---: | :---: | :---: | :---: | :---: | :---: |
| ❌ | ❌ | 1 | 1 | 8 | ❌ |
| ❌ | ❌ | 1 | 8 | 8 | ❌ |
| ❌ | ✅ | 8 | 1 | 8 | ❌ |
| ❌ | ✅ | 8 | 8 | 8 | ✅ |
| ✅ | ❌ | 1 | 1 | 8 | ❌ |
| ✅ | ❌ | 1 | 8 | 8 | ✅ |

The takeaway is unambiguous: **both `SO_REUSEPORT` and `EPOLLEXCLUSIVE` must be paired with one `epoll` instance per thread to reliably eliminate the thundering herd.**

### Why Pin Each Socket to a Single Thread?

Once you settle on one `epoll` instance per thread with `SO_REUSEPORT` or `EPOLLEXCLUSIVE`, binding each accepted socket to the thread that accepted it follows naturally. Keeping every socket inside one thread for its entire lifetime removes per-connection races and locks, slashing code complexity.

Still, it is worth asking the obvious pushback: is there ever a real reason to let multiple threads operate on the same socket? The main argument is mitigating **read starvation** — if a thread happens to host several very busy sockets, quieter sockets sharing that thread may wait longer to be read. Two practical realities blunt that concern:

1. **Severe imbalance is rare in practice**: Because the kernel distributes incoming connections across threads, load averages out naturally; having all hot connections land on one thread while other threads sit idle is an edge case for most workloads.
2. **Read-buffer sizing provides a clean valve**: Tuning down the per-read buffer size for your workload bounds how long any single socket can hold the loop, keeping tail latency in check for neighboring sockets.

---

## Closing Notes

The rewrite took two to three months of spare time, and there is plenty more under the hood than one post can cover. The full code and ongoing work live in the [CppNet GitHub repository](https://github.com/caozhiyi/CppNet).
