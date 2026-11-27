# Domain pack: Java memory on Kubernetes/OpenShift (native leaks)

Use this to check coverage and correctness when the book is about a JVM service whose container memory grows, gets OOMKilled, or disagrees with heap graphs. Verify version-specific details against the JDK the service actually **runs** on (it may compile at one release and run on another, e.g. compile 17 / run 21 — the runtime decides defaults, flags and NMT categories). Cite official docs in the source ledger.

## The central idea: several ledgers that never agree exactly
| Ledger | Who keeps it | What it counts | Where the reader sees it |
|---|---|---|---|
| cgroup memory | Kernel, per container | Anonymous memory + page cache charged to the container; the OOM killer acts on this against the limit | `memory.current`/`memory.stat` (v2), `container_memory_working_set_bytes` (usage minus inactive file) |
| Process RSS | Kernel, per process | Resident pages: RssAnon + RssFile + RssShmem | `/proc/1/status`, `container_memory_rss` (approximately anon) |
| JVM NMT | HotSpot | What the JVM itself reserved/committed, by category | `jcmd VM.native_memory summary` (only if enabled at start) |
| JVM metrics | Micrometer/JMX | Heap pools, non-heap pools (Metaspace, Compressed Class Space, CodeHeap), buffer pools | `jvm_memory_used_bytes`, `jvm_buffer_memory_used_bytes` |
| libc allocator | glibc (or musl/jemalloc) | malloc'd blocks in use and free-but-retained, per arena | `malloc_info` (owner-run only) |

Book-worthy truths:
- Heap used can be flat while RSS climbs: the growth is outside the heap.
- `nonheap` in JVM metrics is **not** "all native": it excludes thread stacks, direct buffers (reported separately as buffer pools), GC data structures, and anything malloc'd by native libraries.
- NMT doesn't see memory allocated by native code outside HotSpot's own tracking (JNI libraries, zlib used via `java.util.zip`, other third-party native libraries). A gap between NMT total committed and RssAnon is a classic signature of a non-JVM native allocation or allocator retention. Verify the claim against the running JDK.
- Committed ≠ resident: reserved/committed address space only costs RSS when touched.
- Page cache counts toward the container but is reclaimable; working set subtracts inactive file pages.

## Memory areas of a JVM process
Java heap (`-Xmx`, or `-XX:MaxRAMPercentage`, default 25% of container limit when no -Xmx) · Metaspace (+ Compressed Class Space, part of Metaspace accounting) · Code cache · Thread stacks (`-Xss`; reserved per thread, resident as touched) · GC structures (G1 remembered sets, marking bitmaps) · Symbols/strings tables · Internal/Other (`Unsafe.allocateMemory`, which backs direct `ByteBuffer`s) · Direct buffers (`-XX:MaxDirectMemorySize`, default ≈ max heap) · Mapped files (`MappedByteBuffer`, file-backed) · malloc from JDK native code and third-party libraries · libc arena overhead and retained free memory.

## Usual suspects for native growth (each has a cheap first evidence)
| Suspect | Mechanism | Cheap evidence (Tier 1 first) |
|---|---|---|
| Unclosed `Inflater`/`Deflater`/`GZIP*Stream`/`ZipFile` | Native zlib state freed only on `end()`/close (or eventually by cleaner) | Code read for `new Inflater`/`GZIPInputStream` without try-with-resources, especially in error paths |
| Direct buffers | `allocateDirect`, Netty pooled direct arenas, NIO | `jvm_buffer_memory_used_bytes{id="direct"}`, Netty metrics, code read |
| Thread growth | Each thread = stack + native structures | `jvm_threads_live_threads` trend; pool configs in code |
| Class loader leak | Metaspace grows per redeploy/script/proxy generation | `jvm_classes_loaded_classes`, Metaspace pool metrics |
| JNI / native libraries | malloc outside NMT | Dependency list; NMT total vs RssAnon gap (if NMT on) |
| glibc arena retention/fragmentation | Many threads → many arenas; freed memory not returned | Growth plateaus with thread count; `MALLOC_ARENA_MAX` in env; NMT flat while RSS grows |
| Code cache | JIT growth, rarely a leak | CodeHeap metrics |
| Heap sizing, not a leak | `-Xmx` + non-heap > limit | Limits vs flags; sums in the bible |

## Separating hypotheses without experiments
- Does growth correlate with **traffic**, **time**, **errors**, **deploys**, or **thread count**? (Splunk timechart vs Grafana series.)
- Does heap/non-heap/direct explain the RSS gap? Sum the JVM metrics and compare with working set over days.
- Is there a code path that acquires a native resource without guaranteed release? Grep + read error handling.
- Was an NMT report or `malloc_info` already captured by someone? Read it.
- Does growth stop at a plateau (allocator retention) or climb until OOMKilled (true leak)?

## Diagnostics the book may explain but the agent never runs
Heap dumps and MAT; class histograms; NMT `detail` and baseline/diff; async-profiler native allocation profiling; jemalloc profiling via `LD_PRELOAD`; `heaptrack`; BCC `memleak`; `malloc_info`/`jcmd System.native_heap_info`; `jcmd System.trim_native_heap` and `-XX:TrimNativeHeapInterval` (recent JDK 17/21 updates — check the exact version). For each: what it shows, cost (pause, overhead, disk, restart needed), and who should run it in a planned window.

## Fixes and mitigations to discuss (with tradeoffs)
Close native resources in `finally`/try-with-resources · bound pools and caches · cap direct memory · set limits with headroom computed from the ledger sum, not from `-Xmx` alone · `MALLOC_ARENA_MAX` · periodic native heap trimming · switching allocator · alert on working set vs limit trend rather than restarts · restarts as mitigation only.
