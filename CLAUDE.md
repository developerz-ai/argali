# Argali: agent contract

In-memory data store in Rust. Redis protocol, thread per core, one engine from unit test to cluster. MIT.
**Stage: docs only. Do not scaffold code, CI or scripts until asked.**

## Response rules
- Lead with the outcome. Terse. Paths and commands exact.
- Disagree when the docs or the user are wrong; give the correction and the source.
- Say what you ran and what it printed. Say what you did not check.

## Which doc wins
1. `docs/spec/`: what Argali must do. Rules have IDs (`DUR-3`). Cite the ID in code, tests and reviews.
2. `docs/idea/`: why, candidates, research. Never binding.
3. Rules marked `P` are proposals. The owner has not accepted them yet; do not present one as decided.

Undecided things live in `docs/idea/08-open-questions.md`. Never settle one silently.

## Where to look
| Before touching | Read |
|---|---|
| Layers, crates, traits | `docs/spec/01-architecture.md` |
| Event loop, messaging, io_uring | `docs/spec/02-runtime-io.md` |
| Hash table, tree, log, allocator | `docs/spec/03-memory-primitives.md`, `docs/idea/04-data-structures.md` |
| Commands, replies, protocols | `docs/spec/04-data-types.md`, `docs/spec/05-protocols-compat.md` |
| MULTI, Lua, multi-key | `docs/spec/06-transactions.md` |
| Log, snapshots, tiering | `docs/spec/07-durability.md` |
| Replication, slots, Raft | `docs/spec/08-cluster.md` |
| Any speed claim | `docs/spec/12-performance.md`, `docs/spec/13-profiling.md` |
| Any Rust | `docs/spec/14-rust-standards.md`, `docs/idea/09-cpu-and-simd.md` |
| Build, profiles, CI, tooling | `docs/spec/17-build-and-dev-loop.md` |
| Upkeep, tracking other projects | `docs/spec/16-maintenance.md` |
| What ships when | `docs/spec/15-releases.md` |

## Hard boundaries
- **Clean room.** Never open Redis 7.4+, Redis module or Dragonfly source: `.claude/rules/clean-room.md`.
- **A human reviews** every change to `unsafe`, the log format, replication and transactions.
- **No change merges without a test** that fails before it and passes after.
- No new third-party dependency, and no C code, without the owner's yes.
- No secrets, private hostnames or client names. DCO sign-off on commits (`git commit -s`).

## Preventive rules (these bite before any symptom appears)
- **Never call the OS clock, disk, network or RNG directly.** Use the env traits. One direct call and a failing seed stops replaying (`ARC-1`).
- **Never touch another shard's data.** Send a message. A shared lock on the data path ends linear scaling (`ARC-2`).
- **Never iterate a hash map where order reaches a reply, the log or a hash.** Replicas and replays diverge.
- **An `fsync` error is fatal for that log.** Retrying can report success after the data is gone (`DUR-6`).
- **Some algorithms are fixed by compatibility.** HyperLogLog hash, geohash width, slot CRC: a "better" one returns different answers (`COM-5`).
- **Redis bitmaps and HyperLogLogs are strings.** `GET` must return the exact bytes whatever the internal encoding.
- **Every allocation sized by the client is bounded first.** `*1000000000\r\n` is 13 bytes of input.
- **No performance claim without a number**, the command that produced it, and the machine.

## Doc rules
Full list: `.claude/rules/docs.md`. One owning doc per fact; link, do not copy. Date what can go stale (`As of 2027-01`). No invented numbers: cite it, measure it, or call it a target.

## Agents and commands
- `.claude/agents/`: architect, rust-engineer, sim-hunter, perf-engineer, compat-engineer, reviewer, upstream-scout, docs-keeper.
- `.claude/commands/`: `/planx`, `/feature`, `/spec`, `/hunt`, `/profile`, `/upstream`.

## What not to build
SQL · a system of record · Hazelcast or Coherence wire compatibility · an enterprise edition · cross-node transactions before 1.0 · Tokio on the data path · a mixed Rust and C engine.
