# ❓ Open questions

Work proceeds on the assumption in the last column. The owner decides; the answer moves to the spec and the row is deleted. Never settle one silently.

## Blocking a public launch

| # | Question | Found so far, 2027-01-01 | Assumption |
|---|---|---|---|
| Q1 | Is the name `ramdb` usable? | **Mostly taken, and by a close neighbour.** See [below](#the-name) | Working title until the owner picks |
| Q2 | MIT alone, or MIT and Apache-2.0 together? | Apache-2.0 adds an explicit patent grant, and the pair is common for Rust crates. Changing later needs every contributor's consent | MIT alone, as the spec says. Decide before the first outside contribution |
| Q3 | Who is the human reviewer for `unsafe`, the log format, replication and transactions? | | Nobody yet, so nothing in those areas can merge |
| Q4 | Which hardware hosts the public benchmarks? | The 64-core target needs a 64-core machine. Cloud instances add noise; some hide the CPU counters [profiling](../spec/13-profiling.md) needs | |
| Q5 | Should Ultimate adopt ramdb as its default cache and queue at 0.3? | | No dependency until 0.3 passes its gate |

### The name

| Place | State |
|---|---|
| crates.io `ramdb` | **Taken 2026-12-18** by an [embedded, RAM-resident key-value store](https://github.com/thruputchain/ramdb), actively released. Same category as ramdb |
| npm `ramdb` | Taken, last touched 2022 |
| GitHub `ramdb` | Taken by a user account with no public repositories |
| PyPI, Docker Hub `ramdb` | Free |
| `ramdb.com`, `.org`, `.net`, `.dev` | Registered |
| `ramdb.io`, `.ai`, `.sh` | No registration found |
| crates.io `ramdb-server`, `ramdb-core`, `ramdb-cli`; GitHub `ramdb-io`, `ramdb-rs` | Free |

The crate matters most: `cargo add ramdb` would install someone else's database. Rename now, while it is free to do so, or publish under prefixed names and accept the confusion.

## Gaps and conflicts in the founding spec

| # | Conflict | Assumption |
|---|---|---|
| Q6 | `store` is the default mode and needs the log, but the log ships in 0.3. What is the default in 0.1 and 0.2? | Memory only, no eviction, and startup says that nothing survives a restart. Asking for `store` is an error, never a silent downgrade |
| Q7 | `MSET`, `RENAME` and `SINTERSTORE` are core commands for 0.1, but cross-shard transactions ship in 0.2 | Bring the scheduler core into 0.1. Keep `MULTI` and Lua in 0.2 |
| Q8 | "Snapshot and reset" is a 0.1 test feature, but snapshots ship in 0.3 | 0.1 resets a namespace from a copy held in memory. Disk snapshots, forks and seed restore stay in 0.3 |
| Q9 | Which Lua? The C implementation matches exactly but is C. A Rust one is safer but must match every quirk. Dragonfly [runs Lua 5.4](https://bullmq.io/news/101023/dragonfly-compatibility) and still supports BullMQ, so exact 5.1 may matter less than feared | C Lua 5.1 behind FFI, sandboxed and fuzzed: [language page](03-language.md#when-c-is-allowed) |
| Q10 | The login picks the project, but Redis logins also name ACL users. How does a project have its own users? | `project` alone is the project's default user; a separator, still to choose, adds a user name |
| Q12 | `unsafe` is allowed in four crates, but a fast hash table needs it too | The raw table lives in the memory crate behind a safe interface |
| Q13 | What is a "Redis core command"? Redis 8 moved JSON, search and more into core | The documented commands of the Valkey version pinned for the release, without modules |
| Q14 | "A regression over 3% blocks the merge", but wall-clock noise can exceed 3% | Block on instruction, allocation and byte counts. Track wall clock nightly on fixed hardware: [PRF-5](../spec/12-performance.md#rules) |
| Q15 | 0.5 adds `durable` on a majority, but its gate is simulation only. Jepsen-style tests are 0.4's gate, before majority writes exist | Run the Jepsen-style suite again as part of the 0.5 gate |
| Q16 | These have no release: TLS, ACLs, metrics, tracing, MCP server, `import`, `doctor`, bindings beyond the embedded library, JCache client, GitHub Action, Testcontainers | Password, TLS and metrics in 0.1, ACLs in 0.2, the rest by demand |
| Q17 | ramdb Console includes backups, but no backup feature is specified | Snapshot copies to S3-compatible storage, specified before 0.4 |
| Q18 | The architecture diagram did not survive the paste into this repo | Redrawn from the text in the [architecture spec](../spec/01-architecture.md). Compare with the original |

## Technical, settled by experiment

| # | Question | Settled by |
|---|---|---|
| Q11 | Is a hash slot a contiguous range of the table, or spread out? Contiguous makes slot moves cheap, but one big `{tag}` then grows the directory | Slot move time, and memory with one huge tag |
| Q19 | Dash-style segments or Swiss tables per segment? | Lookup cycles, bytes per key and worst insert at 1 M, 100 M and 1 B keys |
| Q20 | Which hash function? | Speed at 8 to 32-byte keys, then a flood-resistance review |
| Q21 | One shard per physical core, or per hyper-thread? | Throughput and p99.9 on the benchmark machine |
| Q22 | How many shards in the dev profile? | The 10 MB idle target |
| Q23 | How does `import` copy live data without reading Redis 7.4+ dump formats? | `SCAN` with typed reads against each server version, then a change feed |
| Q24 | One log per shard, or one per device? | Flushes per second on NVMe, cloud disks and laptops |
