# 📊 Performance

**Targets to prove with published benchmarks. Nothing here has been measured.**

| Metric | Target | Measured as |
|---|---|---|
| Throughput, one node | Beat Valkey on the same hardware, and scale near-linearly to 64 cores | `GET`/`SET` mixes; 1, 8, 16, 32 and 64 cores |
| Latency | p99.9 under 1 ms at 70% load, including during snapshots and resharding | Open-loop load at 70% of measured maximum |
| Memory | 30% less than Valkey on small keys and values | Resident bytes per key at 10 M and 100 M keys |
| Cold start, empty | Under 10 ms | Process start to first reply |
| Idle memory, dev profile | Under 10 MB | Resident memory after 60 s idle |
| Binary, compressed | Under 15 MB | Release artifact |

Proposed meaning of "near-linearly": at 64 cores, at least 80% of 64 times one core, on uniform keys without cross-shard commands.

## Techniques

From the founding spec (`O`). Each still has to win its benchmark; one that loses goes back to the owner with numbers.

| Resource | Techniques |
|---|---|
| CPU | SIMD parsing and hash probing, batched lookups with prefetch, NUMA-local memory |
| RAM | Dash-style hash table with no rehash spikes, inline small values, compact encodings, S3-FIFO eviction, snapshots without fork |
| Disk | io_uring with direct I/O, group commit, hot data in RAM and cold values on NVMe |
| Network | Batched I/O, zero-copy send for large values, kernel TLS |
| Hot keys | Detected live, then copied read-only to every core |

All the others, with when they pay and when they hurt: [tricks](../idea/06-tricks.md).

## Rules

| ID | Rule | Src | Proof |
|---|---|---|---|
| PRF-1 | Every published number comes with the command, machine, kernel, versions, settings and raw data | P | Report template |
| PRF-2 | Load is open-loop and latency is measured from the intended send time | P | Stall the server on purpose: the report must show it |
| PRF-3 | Comparisons run both servers on the same machine on the same day, each with its recommended settings | P | Scripts are public |
| PRF-4 | Publish where Argali loses | P | Review |
| PRF-5 | A regression over 3% blocks the merge | O | See below |
| PRF-6 | The load generator is not the bottleneck: it runs on another machine or separate cores, and its own limit is stated | P | Calibration run |

### How PRF-5 works

Wall-clock time on shared CI machines varies by more than 3%. Proposed split:

| Signal | Blocks a merge? | Why |
|---|---|---|
| Instructions per operation | Yes, over 3% | Repeatable |
| Allocations per operation | Yes, any increase on the hot path | Exact |
| Bytes per key | Yes, over 3% | Exact |
| System calls and messages per command | Yes, any increase | Exact |
| Throughput and percentiles | Nightly, fixed hardware. A confirmed drop over 3% blocks the release | Noisy, but it is what users feel |

Instruction counts miss cache misses, so the nightly run is not optional.

## Workloads

| Name | Shape |
|---|---|
| `small` | 16-byte keys, 32-byte values, 80% reads, uniform |
| `skew` | Same, Zipfian: a few hot keys |
| `one-key` | Every client on one key: the worst case for sharding |
| `pipeline` | Batches of 10 and 100 |
| `values` | 1 KB, 16 KB, 1 MB |
| `multi` | `MSET` and `MULTI` across shards: our weak spot, so always shown |
| `types` | Hash, list, sorted set and stream operations |
| `connections` | 10,000 mostly idle clients |
| `expiry` | One million keys due in the same second |
| `bullmq` | A real queue workload |
| `background` | `small` during a snapshot, during resharding, and at the memory limit |
| `epoll` | `small` without io_uring, as in a container |

Tools: our own generator, plus [memtier_benchmark](https://github.com/RedisLabs/memtier_benchmark) as an outside check. It is GPL-2.0: run it, never link or copy it.

Finding out why a number is bad: [profiling](13-profiling.md).
