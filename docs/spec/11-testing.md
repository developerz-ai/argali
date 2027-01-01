# 🧪 Testing

**The simulator is built before the database, because trust is the hardest thing for AI-written storage code to earn.**

| Layer | Proves |
|---|---|
| Deterministic simulation | Crashes, partitions and disk faults never break a mode's promise. Every failure replays from a seed |
| Differential tests | Random commands give the same replies as Valkey |
| Valkey test suite (BSD) | Known edge cases behave the same |
| Real client suites | redis-py, ioredis, go-redis, Jedis and BullMQ work unmodified |
| Fuzzing | Parsers and file formats survive hostile input |
| Jepsen-style tests | Cluster guarantees hold on real machines |
| Benchmarks on every merge | A regression over 3% blocks the merge |

## Rules

| ID | Rule | Src | Proof |
|---|---|---|---|
| TST-1 | No change merges without a test that fails before it and passes after | O | CI runs the new test against the base commit |
| TST-2 | Every simulator failure replays from its seed | O | CI runs each seed twice and compares hashes |
| TST-3 | Compatibility results, benchmarks and simulator seeds are public | O | Links in the README |
| TST-4 | A failing seed becomes a permanent regression test | P | Review |
| TST-5 | A failing seed is never called flaky. Same commit and seed, same result, or the simulator itself has a bug | P | TST-2 |
| TST-6 | The checkers are checked: planted bugs must be found within a set number of seeds | P | Mutation job |
| TST-7 | `unsafe` code runs under Miri where Miri can run it, and under sanitizers where it cannot | O | CI jobs |
| TST-8 | SIMD code is compared with its scalar twin at every length, alignment and CPU level | P | Property tests |

## The simulator

One process, one thread, many nodes. It replaces the env with controllable versions.

| Env | Faults |
|---|---|
| Clock | Jumps, skew between nodes, slow nodes |
| Disk | Torn writes, lost unflushed writes, flush errors, corrupt reads, full disk, slow disk |
| Network | Delay, loss, duplicates, reordering, partitions, one-way partitions |
| Process | Crash at any step, restart, pause and resume |
| Memory | Allocation at the limit |
| Scheduling | Shards interleave in random order |

Each seed enables a random subset of faults, because all faults at once hides bugs that need a calm system.

**What it cannot see:** real kernel behaviour, real memory ordering between threads, compiler bugs, and performance. Those need the layers below.

## Concurrency

| Code | Tool |
|---|---|
| Rings, seqlocks, anything with atomics | [loom](https://github.com/tokio-rs/loom), every interleaving of a small case |
| Larger combinations | [shuttle](https://github.com/awslabs/shuttle), random schedules |
| Small `unsafe` functions with a clear contract | [Kani](https://github.com/model-checking/kani), proofs up to a bound |
| Undefined behaviour | [Miri](https://github.com/rust-lang/miri) |
| Real threads | ThreadSanitizer, on x86-64 and Arm64 |

x86-64 hides missing orderings. Arm64 does not, so both are required.

## Valkey's suite

It [supports an external server](https://github.com/valkey-io/valkey/blob/9.2.2/tests/README.md) with `--host` and `--port`, and skips tests tagged `external:skip`. Also useful: `--ignore-encoding`, `--singledb`, `--cluster-mode`. Every skipped or failing test is listed with a reason. The list may only shrink.
