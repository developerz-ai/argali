# 🔥 Hot spots and profiling

**Measure, name the mechanism, change one thing, measure again.** "The flame graph got narrower" is not a result.

## Rules

| ID | Rule | Src | Proof |
|---|---|---|---|
| HOT-1 | No optimization merges without a profile that points at it and a before/after table | P | Pull request template |
| HOT-2 | Every finding names its mechanism: instructions, branch misses, cache misses, contended lines, system calls, or waiting | P | Review |
| HOT-3 | Profile release builds with frame pointers and line tables | P | `profiling` build profile |
| HOT-4 | The hot path has a written budget per stage, kept in the repo and checked | P | Instruction count per stage in CI |
| HOT-5 | An optimization that does not beat the noise is reverted, even if it is clever | P | Five runs, median and spread |
| HOT-6 | A running server can record a short CPU profile on request, for administrators only | P | Admin API test; overhead under 1% when off |

## The loop

1. **Reproduce** with a named [workload](12-performance.md#workloads). Save the baseline.
2. **Classify** before sampling: is the core busy, waiting, or starved of work?
3. **Sample** with the tool from the table below.
4. **Write down one cause** and the number it should change.
5. **Change one thing.** Five runs each side.
6. **Keep or revert.** Record losing attempts too, so nobody repeats them.
7. **Guard it** with a count in CI.

## Symptom to tool

| Symptom | First tool | Then |
|---|---|---|
| CPU is busy, cause unknown | `perf record --call-graph fp`, or [samply](https://github.com/mstange/samply) | [Flame graph](https://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html), `perf annotate` |
| Few instructions per cycle | `perf stat --topdown` | Memory-bound: `perf mem`. Front-end-bound: PGO and BOLT |
| Slower as cores are added | `perf c2c` | Find the shared line: it should not exist, by ARC-2 |
| Core idle while requests wait | [Off-CPU analysis](https://www.brendangregg.com/offcpuanalysis.html) | Wake-ups, disk, a full ring |
| p99.9 bad, median fine | Slow-turn log, `perf sched timehist` | Long command, expiry burst, page faults, interrupts |
| One shard overloaded | Load per core, hot key list | Copy the key, split it, or move the slot |
| Too many system calls | `perf trace -s` | Batching, registered buffers |
| Memory grows | [dhat](https://docs.rs/dhat), slab statistics | Fragmentation, or stale timers |
| TLB misses | `perf stat -e dTLB-load-misses` | Huge pages on the table |
| "Would fixing this help at all?" | [Coz](https://github.com/plasma-umass/coz) | It speeds code up virtually. Its Rust support has known issues |
| Did the change cost instructions? | [Gungraun](https://github.com/gungraun/gungraun) | The CI gate |
| Micro-benchmark of one function | [Divan](https://github.com/nvzqz/divan) | Only after a profile named the function |

Cloud machines often hide hardware counters. Use bare metal for cache and top-down work.

## Where we expect the heat

Hypotheses, in order. The first real profile replaces this table.

| # | Suspect | Sign | First moves |
|---|---|---|---|
| 1 | System calls and the kernel network stack | Kernel share of the profile | Batch, multishot, fewer wake-ups |
| 2 | Cache misses in the hash table | Stalls on bucket and entry loads | Batch and prefetch, inline values |
| 3 | Messages between shards | Contended ring lines | Larger batches, place connections near data |
| 4 | Copying values | `memcpy` | Send by reference, register buffers |
| 5 | Parsing and writing replies | Branch misses | SIMD, tables |
| 6 | Allocator | Time in slab code | Arena per turn, recycle warm blocks |
| 7 | Bookkeeping on reads: eviction, expiry, statistics | Writes during `GET` | Write only when the value changes; sample |
| 8 | Scheduler for multi-shard commands | Queue scans | Fast path for one shard |

## Stage budget

For a small `GET` in a pipeline. Filled in from the first working build, then only lowered.

| Stage | Instructions | Cache misses expected |
|---|---|---|
| Parse | to measure | 0 |
| Hash and look up the command | to measure | 0 |
| Find the key | to measure | 1 |
| Bookkeeping | to measure | 0 |
| Write the reply | to measure | 0 |

## Build for profiling

```toml
[profile.profiling]
inherits = "release"
debug = "line-tables-only"
strip = false
```

```bash
RUSTFLAGS="-C force-frame-pointers=yes" cargo build --profile profiling
```

CPU background: [CPU, caches and SIMD](../idea/09-cpu-and-simd.md).
