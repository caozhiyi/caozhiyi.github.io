---
seoTitle: "Production JVM Performance Troubleshooting: Flame Graph Blind Spots, JProfiler Thread Blocking, and RingBuffer Pitfalls"
---

# Production Performance Troubleshooting: From Flame Graph Blind Spots to RingBuffer Pitfalls

During a customer delivery project at a previous company, we ran into a series of serious performance issues. Because no staging environment could reproduce the production traffic scale, we could only observe system behavior and collect diagnostic data during daily production peak hours. Peak traffic came only once a day — miss the window, and you had to wait until tomorrow. On top of that, operating directly on a live production environment demanded extreme caution, which made every round of profiling slow and delicate. The whole process was painful and drawn out, so I wrote it down here.

*Linux High-Performance Server Programming* lays out the fundamentals of designing high-performance services. Boiled down, three principles stand out:

1. **Avoid blocking I/O.** Modern operating systems provide event-driven models — `epoll` on Linux, `IOCP` on Windows, `kqueue` on macOS. Applications can combine non-blocking I/O with I/O multiplexing to monitor network I/O events inside a single thread (Java's `NIO` wraps these same OS primitives), avoiding the one-socket-per-thread trap.
2. **Do not create far more compute threads than physical CPU cores.** The thread is the OS's basic unit of CPU scheduling. Once a small number of threads can already saturate the CPU, adding more threads does not increase throughput; it only triggers excessive context switching. Context switches waste precious CPU cycles and pollute CPU caches, causing `cache line miss` stalls while the processor waits on main memory.
3. **Keep hot paths lean.** Choose the right algorithms, data structures, and SDK APIs, and be ruthless on hot code paths. If a function runs 10 million times a day, shaving off a single millisecond makes a dramatic difference to overall throughput.

Since we know what high-performance code looks like, a slow service almost certainly violates one or more of these principles. Performance tuning, then, is simply finding those violations and fixing them.

### Flame Graphs and Their Blind Spot

My first instinct was to capture flame graphs to see which call stacks were burning CPU time. Because the services ran inside Docker containers with restricted kernel permissions, capturing profiler data directly failed at first. We eventually worked around it by launching a separate privileged sidecar container sharing the target container's `network` and `pid` namespaces.

First, the CPU flame graph:

```bash
async-profiler --fdtransfer -e cpu -d 120 -f cpu.html <pid>
```

![CPU flame graph](/images/articles/production-performance-troubleshooting-1.png)

There was no single massive plateau dominating the graph, but fastjson's `JSONPath.extract` stood out — it alone accounted for roughly 10% of active CPU time, making it an obvious candidate for optimization.

Next, the memory allocation flame graph:

```bash
async-profiler --fdtransfer -e alloc -d 120 -f alloc.html <pid>
```

![Memory allocation flame graph](/images/articles/production-performance-troubleshooting-2.png)

The same function — `JSONPath.extract` — showed up again, responsible for nearly 15% of memory allocations and driving up Young GC overhead.

A CPU flame graph works by sampling thread execution stacks on the CPU at a fixed interval and aggregating identical stacks. There is a hidden assumption here: **a stack frame only gets sampled if it is actively running on the CPU.** If threads are blocked waiting on I/O, they simply do not appear in a CPU flame graph. That blind spot caught me off guard at first.

### Three Bottlenecks Exposed by the Thread Timeline

How do you see threads that are stuck waiting on I/O? A colleague suggested JProfiler. Its thread history view works much like taking periodic `jstack` snapshots and laying out every thread's state along a visual timeline, making it immediately obvious where threads are blocking.

![JProfiler thread timeline view](/images/articles/production-performance-troubleshooting-3.png)

Looking at the timeline, the problem jumped right off the screen: threads were spending huge stretches blocked rather than doing useful CPU work. Drilling into individual snapshots revealed three clear bottlenecks:

1. Periodic blocking network I/O calls — registering metadata, reporting aggregate stats, and pushing detailed records.
2. Inter-thread data exchange through a RingBuffer, where producers frequently failed to write while consumers struggled to keep up.
3. Heavy logging on the hot path, stalling worker threads on disk I/O.

Let's unpack each one:

1. **Synchronous blocking network calls disguised as async.** Every network call across the service was synchronous and blocking. The code tried to look asynchronous by offloading calls to separate thread pools so the main worker thread wouldn't stall. Compared to true I/O multiplexing, that has two severe flaws: first, you have to maintain extra thread pools whose threads sit idle waiting for responses, burning a scarce OS resource and aggravating thread contention; second, you cannot saturate network bandwidth because concurrency is hard-capped by pool size, and scaling pool size is expensive.
2. **The RingBuffer pitfall under heavy thread contention.** We had benchmarked the RingBuffer locally — it moved over 20 million items in ten seconds — so we took its throughput for granted and ignored the effect of thread count. A RingBuffer is a classic producer-consumer structure, but with far too many threads crowded into the same process, writing data into the buffer does not guarantee the OS scheduler will promptly wake and run the downstream consumer thread. As a result, producers stalled on a full buffer while consumers fell behind. Under `BlockingWait`, threads blocked on OS locks whenever the buffer was full or empty. When we switched to `YieldWait`, things actually got worse: **kernel-space CPU usage shot past 50%.** Under `BlockingWait`, blocked threads at least yielded the CPU and went to sleep; under `YieldWait`, worker threads never truly slept — calling `yield` kept them in the runnable queue constantly fighting for CPU time alongside dozens of other runnable threads, forcing the OS into relentless context switching.
3. **Disk I/O dragging down the CPU.** Little needs to be said here. The lesson is simple: never log excessively on hot code paths.

Re-architecting the entire threading model mid-delivery was too costly and risky, so we focused on cutting I/O frequency instead. First, we extended cache TTLs to reduce periodic network refreshes. Second, we stripped routine logs from the hot path, leaving only error logs.

### Periodic Oscillations Along a Synchronous Chain

Once those fixes rolled out, the ingestion service itself stopped showing obvious bottlenecks. Under peak production traffic, however, a new set of symptoms emerged:

1. ClickHouse hit its resource limits first — disk and CPU spiked intermittently, background maintenance slowed down, and the ingestion consumer repeatedly paused consumption.
2. Even after ClickHouse recovered, per-minute ingestion volume began oscillating wildly in a strange, regular wave pattern.

Because all network calls in the ingestion service were synchronous and serialized — with "async" meaning nothing more than waiting on another thread — every service in the pipeline was tightly coupled. When any single hop slowed down, the entire chain slowed down together. From external metrics alone, it was impossible to tell cause from effect.

To break the chain apart, we instrumented every outbound network call in the ingestion service and logged any request whose latency crossed a threshold. Aggregating those logs into per-timestamp average latency bar charts gave us a clear picture:

![Downstream API latency distribution across two nodes](/images/articles/production-performance-troubleshooting-4-en.png)

Across two separate nodes, latency on the downstream data-receiver API exhibited clear periodic spikes — matching in both frequency and exact timing.

![Ingestion consumer rows written per minute](/images/articles/production-performance-troubleshooting-5-en.png)

Overlaying that against the consumer's per-minute ingestion chart, the spikes and troughs lined up to the minute. That gave us two concrete conclusions:

1. Latency spikes on the downstream data-receiver API were driving the periodic drops in ingestion throughput.
2. Because two independent nodes spiked in lockstep, both were almost certainly being hit by the same underlying periodic factor.

Following that lead, we traced the root cause to the downstream data-receiver service's caching logic: periodic, batch-sized disk flushes were intermittently choking processing speed. Once the caching logic was fixed, the oscillations disappeared completely.

### Lessons Learned

From late September to late October, we went through these rounds of investigation for 17 consecutive days without a single day off — heading into each daily traffic peak full of hope, and walking out deflated when the graphs stayed ugly. No pain, no gain, as the saying goes. A few lessons stuck with me:

1. **Hypothesize boldly, verify rigorously — and value verification more.** Early on we wasted days acting on gut guesses without solid evidence. In production, every unproven guess costs an entire day's traffic window.
2. **You can only optimize what you can observe.** Good diagnostic tools are half the battle. Without the right instrumentation — switching from CPU flame graphs to thread timelines, then adding outbound latency logging — troubleshooting degrades into chasing shadows.
3. **Performance has to start from the very first line of code.** The later you discover a performance flaw, the steeper the cost to fix it. Wait until delivery, and you are forced into painful compromises where neither functionality nor performance comes out whole.
