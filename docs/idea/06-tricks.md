# 🃏 Tricks on one page

**A trick is a hypothesis until its check has run on our benchmark machine.** None of these has been measured by us yet. Detail lives in [structures](04-data-structures.md), [algorithms](05-algorithms.md) and [CPU](09-cpu-and-simd.md).

## Try in this order

Ordered by expected return for the effort. Stop at the first one not yet done.

| # | Step | Why first |
|---|---|---|
| 1 | Measure correctly: open-loop load, pinned cores, percentiles | Every later step trusts this |
| 2 | Share nothing between cores | No tuning beats having nothing to contend for |
| 3 | Batch everything: reads, lookups, messages, flushes, sends | Divides every fixed cost by the batch size |
| 4 | One cache miss per lookup | DRAM is half of a fast command's budget |
| 5 | Inline small keys and values | Removes the second miss and the allocator |
| 6 | No allocation on the hot path | Predictable latency |
| 7 | SIMD for parsing and tag probes | Only pays once the data is already in cache |
| 8 | LTO, one codegen unit, PGO, then BOLT | Free, once benchmarks can be trusted |
| 9 | Everything else | Only when a profile points at it |

## Cores and messages

| Trick | Pays when | Hurts when | Check |
|---|---|---|---|
| One thread per core, pinned | Always on a dedicated host | CPU-limited containers: read the cgroup quota first | Throughput against cores |
| One writer per key | Always | One key takes most of the load: see hot keys | Atomics on the data path: zero |
| SPSC ring per pair of cores | Cross-shard traffic | Memory grows with the square of cores: allocate lazily | HITM count |
| Send batches of messages, ring the doorbell once | Under load | Adds latency when idle: flush at the end of each loop turn | Wake-ups per command |
| Cache the other side's ring index | Ring neither full nor empty | Forgetting to refresh before reporting full | `perf c2c` |
| Run locally when the key is ours | Smart clients, pinned connections | | Share of local commands |
| Move the connection to the data | One connection uses one shard's keys | Connections that touch everything | Messages per command |
| Spin briefly, then sleep | Load is steady | Laptops, shared hosts: dev profile sleeps at once | Idle CPU |
| Cooperative budget per loop turn | Long commands exist | Budget too small: switching overhead | p99.9 while `KEYS` runs |

## Memory

| Trick | Pays when | Hurts when | Check |
|---|---|---|---|
| Store integers as integers | Counters | Must print back the identical bytes: `007` is not 7 | Round-trip property test |
| Inline short strings | Small keys and values | Entry grows for everyone | Bytes per key |
| Length and prefix beside the handle | Many similar lengths | Shared prefixes such as `user:` beat it: use the last bytes | Handle follows per compare |
| 32-bit handles | Under 4 G blocks per shard | | Bytes per entry |
| TTL stored only when set | Most keys have none | | Bytes per key, with and without |
| Packed blocks for small collections | Under about 128 elements | Linear scans past that | Crossover benchmark |
| Shared dictionary of field names | Many hashes with the same fields | Unique fields: pure overhead | Bytes per hash |
| Arena for each loop turn | Parsing and replies | A reference escapes the turn | Allocation counter |
| Return remote frees in batches | Values freed by another shard | Memory looks used until collected | Resident memory |
| Move blocks out of sparse slabs | After mass deletes | Costs memory bandwidth: do it when idle | Resident over live bytes |
| [Mesh](https://arxiv.org/abs/1902.04738)-style page merging | Fragmented, pointers cannot move | Handles already allow moving | Resident memory |
| Commit memory on first touch | Idle and dev targets | First-touch faults under load: prefault in production | Page faults |
| Buffers only while data is pending | Thousands of idle connections | | Bytes per idle connection |

## Hash table

| Trick | Pays when | Hurts when | Check |
|---|---|---|---|
| Fingerprint tags with SIMD compare | Always | | Key compares per lookup |
| Split one segment, never the table | Always | More directory indirection | Worst insert latency |
| Neighbour and stash buckets | High fill | Extra probe on a miss: mark overflow in the bucket | Fill at first split |
| Batch and prefetch | Pipelines or many clients | A single small request | Cycles per lookup against batch size |
| Cursor by hash prefix | `SCAN` during growth | | Simulator invariant |
| Seed per process | Untrusted clients | | Collision attack test |
| Merge segments after mass deletes | Keyspace shrank | Flapping: use separate limits | Memory after `DEL` |

## Trees, lists, streams

| Trick | Pays when | Hurts when | Check |
|---|---|---|---|
| Counts in inner nodes | `ZRANK`, `LINDEX` | One more write per level | Inserts per second |
| Scores as sortable integers | Always | `-0.0` and infinities need care | Property test against float order |
| Fill the last leaf on append | Streams, time-ordered scores | | Bytes per entry |
| Delta-encode within a leaf | Streams | Random deletes inside leaves | Decode cycles |
| Keep the last leaf's handle | Monotonic inserts | | Nodes visited per insert |
| Bulk build from sorted input | Restore, `ZUNIONSTORE` | | Time to load |

## Network

| Trick | Pays when | Hurts when | Check |
|---|---|---|---|
| Multishot accept and receive, provided buffers | io_uring available | Older kernels | System calls per command |
| One send per connection per turn | Pipelines | | Packets per command |
| `MSG_ZEROCOPY` for large replies | Above [around 10 KB](https://docs.kernel.org/networking/msg_zerocopy.html), says the kernel | Small ones: page pinning costs more | Crossover benchmark |
| [Zero-copy receive](https://docs.kernel.org/networking/iou-zcrx.html) | Large values, supported NIC | Needs header split and flow steering | CPU per GB |
| [Kernel TLS](https://docs.kernel.org/networking/tls.html) | Large values over TLS | Small replies | CPU per GB |
| [Busy polling](https://docs.kernel.org/networking/napi.html) | Latency above all else | Burns a core | p99.9 |
| Answer errors and `PING` in the parser | Health checks | | |

## Disk

| Trick | Pays when | Hurts when | Check |
|---|---|---|---|
| Group commit | Concurrent writers | One slow writer: cap the wait | Flushes per command |
| Preallocate and reuse segments | Always | | Metadata writes |
| Direct I/O with aligned buffers | We already cache | Filesystems that reject it: detect and fall back | Double caching |
| Registered buffers and files | io_uring | | Cycles per write |
| One log per shard | Many cores, NVMe | Flush count: batch across shards on slow disks | IOPS |
| Keys in RAM, values on flash | Large cold values | Values under a few hundred bytes | RAM per key |
| Two reads to promote | Scans should not evict hot data | | Hit ratio under scan |
| Trained dictionaries | Many similar small values | Dictionary must live as long as its data | Ratio and CPU |

## Latency

| Trick | Pays when | Hurts when | Check |
|---|---|---|---|
| Free large objects in slices | `DEL` of a million-element set | | p99.9 during `DEL` |
| Cap expiries and evictions per turn | Mass expiry | Memory briefly over the limit | p99.9 at a shared deadline |
| Snapshot in the gaps | Always | Never finishes at full load: guarantee a minimum rate | Snapshot duration |
| Shed load before queues grow | Overload | | Latency at 120% load |
| Requests carry their age | Client already timed out | | Wasted work |

## Testing

| Trick | Pays when | Check |
|---|---|---|
| Everything nondeterministic behind a trait | Always | Same seed, same hash, twice in CI |
| Swarm testing: each seed enables a random subset of faults | Rare interactions | Distinct states reached |
| Buggify: rare branches made common under simulation | Queue full, short read, split | Coverage of cold paths |
| Shrink failing runs automatically | Always | Steps in the final trace |
| Scalar code as the oracle for SIMD | Always | Random inputs at every length and alignment |
| Plant bugs on purpose | Trusting a checker | Time to find each one |

## Folklore to ignore

| Claim | Why it is wrong here |
|---|---|
| "Lock-free is faster" | Not sharing is faster. Atomics on a contended line cost as much as a lock |
| "Rust needs `unsafe` to be fast" | Usually it needs a slice and one length check |
| "More shards than cores hides stalls" | It adds context switches and hides the stall from the profile |
| "AOF means durable" | Only if the reply waits for the flush |
| "Disable huge pages for Redis" | That advice is about `fork()` |
| "Average latency is fine" | Clients making many calls see the tail: [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/) |
