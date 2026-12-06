---
seoTitle: "What a C++ Network Library Actually Does: Designing CppNet"
description: "Inside the design of CppNet, a cross-platform C++11 asynchronous TCP networking library — covering non-blocking sockets, unifying epoll and IOCP behind a Proactor API, multi-threaded event loops, thundering-herd handling, and chunked ring buffers."
---

# What a C++ Network Library Actually Does: CppNet

Plenty of battle-tested networking libraries already exist, yet building one from scratch still taught me more than reading any stack of documentation ever could. This post walks through three questions:

1. What does a TCP networking library actually do?
2. What engineering problems come up along the way?
3. How does CppNet solve them?

---

## From Blocking Sockets to I/O Multiplexing

Native OS sockets are synchronous and blocking by default. Call `send`, and your thread stalls until the payload is copied into the kernel's send buffer — or sits there waiting for space (or a timeout) if the buffer is full. Call `recv`, and the thread stalls until bytes arrive in the receive buffer.

The downside of blocking I/O is obvious: it is like not being allowed to look at your phone in the bathroom — nobody puts up with that for long. A client can sometimes get away with dedicating one thread to block on `recv`, but spinning up a blocking thread per socket on a server falls apart quickly. Early Apache took that path, which is why Nginx exists.

What if sockets didn't block at all? Instead, I/O calls return immediately, and the OS notifies user space once a socket is ready or an operation finishes. That is the core idea behind I/O multiplexing, and every mainstream OS supports it. On Windows, CppNet creates asynchronous overlapped sockets via `WSASocket`; on Linux, it marks sockets non-blocking with `O_NONBLOCK` via `fcntl`.

Once sockets stop blocking, calls return right away regardless of whether data moved, leaving us to collect notifications afterward. Older code relied on `select` and `poll`, both of which have well-known scalability limits I won't rehash here. Today, `IOCP` on Windows and `epoll` on Linux are the standard event-notification mechanisms. Register your sockets with the event loop, let the OS track which ones are ready to read or have finished sending, and let it wake user space when something happens. With that, you have every building block needed for asynchronous socket I/O.

There is, however, a fundamental difference between the two. `IOCP` performs the actual data transfer for you and reports back once the work is done. Hand it a send buffer, and it writes the bytes and replies, *"Done."* Hand it a read buffer, and it fills it from the socket and replies, *"Here's what came in."* Application code never has to issue another read or write syscall after getting notified.

`epoll` works differently. It only tells you that a socket is readable, writable, or has an incoming connection — it never moves bytes on your behalf. When an event fires, `epoll` just taps you on the shoulder and says, *"Your turn."* Think of `IOCP` as an eager assistant who completes the whole errand and hands you the result, and `epoll` as a terse coworker who tells you the job is ready and walks away. That is the classic distinction between **Proactor** and **Reactor**. In a networking library, application code is the caller you want to keep simple, so CppNet exposes a **Proactor** API to push as little work onto users as possible. Boost.Asio follows the same Proactor model, whereas libevent is a classic Reactor library.

Put simply, the core job of a networking library comes down to three things: make sockets non-blocking or asynchronous, delegate event monitoring to the OS, and deliver completions upward via callbacks. Everything else exists to support that loop.

---

## Cross-Platform Abstraction and Three-Layer Architecture

Simple enough on paper. Now let's look at the real problems you hit once you start writing code, and how CppNet handles them.

The first hurdle is portability: how do you abstract OS primitives so upper layers stay completely platform-agnostic? Socket APIs and event models differ significantly between Windows and Linux. The key is deciding upfront which operations upper layers actually need, declaring them in shared public headers, and selecting platform-specific code at compile time via the `__linux__` macro (defined automatically when compiling on Linux). Everything else stays tucked inside platform-specific source files. For the event driver itself, CppNet defines a virtual base class for event notifications, with each platform supplying its own subclass — much like how Nginx achieves polymorphism in C through function pointers.

Because `epoll` and `IOCP` follow different patterns, how do we present `epoll` behind a Proactor API too? By adding a worker layer right above `epoll` that executes the actual socket reads and writes. That gives CppNet a three-layer architecture:

```mermaid
flowchart TD
    L1["Interface Layer (Public API & Callbacks)"]
    L2["Session Layer (Socket Lifecycle & Data I/O)"]
    L3["Event Driver Layer (epoll / IOCP)"]
    L1 --- L2 --- L3
```

Layers notify upward via callbacks. The event driver layer hides `epoll` and `IOCP` behind one interface, while the session layer bridges the behavioral gap: on Windows it simply copies out data that `IOCP` has already received, whereas on Linux it responds to readiness notifications by calling `send` or draining all available bytes from the socket's receive buffer.

---

## epoll Trigger Modes and Threading Models

Why does the Linux path have to drain the entire receive buffer on a read event? That comes down to `epoll`'s two trigger modes: Level-Triggered (LT) and Edge-Triggered (ET).

- **Level-Triggered (LT)**: As long as unread bytes remain in a socket's receive buffer, the next `epoll_wait` will fire again — even if no new data arrived in between.
- **Edge-Triggered (ET)**: The kernel notifies you only once when new data arrives. If you leave bytes behind in the buffer, subsequent `epoll_wait` calls stay silent until fresh data shows up.

LT tends to be slightly less efficient than ET. Inside the kernel, `epoll` maintains two structures: a **red-black tree** tracking all registered sockets (along with their handles and callbacks), and a **ready list** holding descriptors with active events. Under ET, `epoll_wait` simply drains the ready list and returns; under LT, sockets that still have unread data have to be placed back onto the ready list.

CppNet uses Edge-Triggered mode. The well-known catch with ET is **read starvation**: if two sockets share a thread and the first is saturated with inbound traffic, looping until `EAGAIN` can monopolize the thread and delay reads on the second socket, which clients experience as sluggish responses. There is no free lunch here — choosing a trigger mode and bounding per-iteration reads comes down to your workload.

Next is the threading model. `IOCP` manages its own internal thread pool — you pass a concurrency count when creating the completion port and let Windows schedule threads. `epoll` leaves threading entirely to you, forcing a choice: **should all threads share a single `epoll` instance, or should each thread own its own?**

- **One `epoll` instance per thread**: Every accepted socket lives its entire life — connect, read/write, close — on a single thread, with initial placement left to the kernel (paired with `SO_REUSEPORT` to avoid the thundering herd). The downside is potential load imbalance when connection lifetimes or traffic profiles vary widely, but lock contention drops close to zero.
- **One shared `epoll` instance across threads**: Now you have to guard against concurrent reads on the same socket across threads — what if thread A is still reading when thread B gets woken up by another read event on that same descriptor? `epoll` solves this with `EPOLLONESHOT`: once an event fires, the kernel disarms the descriptor until your code explicitly re-arms it.

As with most systems work, there is no universally right answer — only trade-offs that fit a given workload. On Linux, CppNet exposes an initialization flag so callers can pick either model.

---

## Non-Blocking Accept and the Thundering Herd

So far we have looked at data I/O; what about accepting new connections?

After creating a socket and binding it to an address and port, a server calls `accept`. Normally `accept` blocks, but since all our sockets are non-blocking, it returns immediately whether or not a client is waiting. Rather than busy-polling, we register the listening socket with the event driver just like any data socket.

That raises a question: which event instance watches the listening socket? `IOCP` has only a single handle, so there is nothing to decide — post the accept operation and let Windows pick a thread to wake.

With `epoll`, you hit another design fork. Under the "one `epoll` per thread" model, if every thread watches the same listening socket, a single incoming connection wakes every waiting thread even though only one can `accept` it — the classic **thundering herd** problem.

There are two standard ways out. One borrows from Nginx: guard the listening socket with a global mutex so only one thread (or worker process, in Nginx's case) registers it in `epoll` at a time, piggybacking basic load balancing on top. The other uses **`SO_REUSEPORT`**, letting multiple listening sockets bind to the same address and port so the kernel itself decides which thread to wake.

---

## TCP Framing and the Chunked Ring Buffer

With connections and I/O in place, one key piece remains: buffer management. Should raw bytes from `recv` be handed straight to application code, or buffered inside the library?

TCP is a byte stream with no built-in message boundaries. A single `recv` can easily return half a message, leaving the application unable to parse anything until the rest arrives. A practical networking library therefore maintains an internal buffer that grows dynamically for arbitrary payloads while keeping memory copies to a minimum.

In its session layer, CppNet uses a **loop-buffer (chunked ring buffer)** backed by a memory pool. Each fixed-size block maintains its own read and write pointers, and blocks are chained into a linked list with another pair of read/write pointers tracking the list itself. Appending incoming bytes simply writes sequentially into the tail block or links in a fresh block from the pool — existing data never gets shifted or re-copied.

The last piece is moving bytes efficiently between the kernel and this chunked buffer. Early on, I allocated a temporary stack buffer for `recv` and `send`, then copied between the stack buffer and the `loop-buffer` — paying an unnecessary extra copy on every call. Switching to Linux's scatter/gather syscalls — **`readv` and `writev`** — lets the kernel read directly into or write directly from multiple non-contiguous blocks in a single syscall, advancing pointers afterward by the returned byte count. It fits the linked-chunk layout of `loop-buffer` like a glove.

---

## Closing Notes

It took about six months of spare time across two jobs to get CppNet into shape, and writing it down felt like a good milestone.

The full source lives in the [CppNet GitHub repository](https://github.com/caozhiyi/CppNet) — issues, feedback, and discussion are always welcome.
