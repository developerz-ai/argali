# 🐏 Argali

**An in-memory data store in Rust that speaks the Redis protocol, uses every core, and runs the same from a unit test to a production cluster.** MIT, every feature in the open repository.

The argali is the largest wild sheep on Earth: the biggest ram there is.

> 🚧 **Status, 2027-01: design stage.** This repo holds the specification and the agent setup. There is nothing to install yet, and every performance number below is a target, not a measurement.

## Why

- **One server for the whole path.** Redis, Valkey and Memcached clients connect unchanged. The same engine runs embedded in a test, as a single binary, or as a cluster.
- **The paid features, open.** Flash tiering, active-active and a durable mode, with no enterprise edition.
- **Queues, rate limits, locks and schedules as native types**, instead of Lua scripts copied between projects.
- **Each mode says what a crash can lose.** `cache`, `store`, `durable` and `geo` each state it in one line.
- **Trust is built first.** The deterministic simulator comes before the database, and every failure replays from a seed.

## What it will feel like

```bash
argali                           # a server on localhost:6379, tuned to the machine
argali dev                       # one shared dev server; prints this project's REDIS_URL
argali run -- npm test           # a throwaway database for one command
argali import redis://host       # copy live data from Redis or Valkey
argali doctor                    # find problems and print the fix
```

## Targets

| Metric | Target |
|---|---|
| Throughput, one node | Beat Valkey on the same hardware; near-linear scaling to 64 cores |
| Latency | p99.9 under 1 ms at 70% load, including during snapshots and resharding |
| Memory | 30% less than Valkey on small keys and values |
| Cold start, empty | Under 10 ms |
| Idle memory, dev profile | Under 10 MB |
| Binary, compressed | Under 15 MB |
| Redis core commands | 100% of documented commands by 1.0, exceptions listed publicly |

How each one gets proved: [performance spec](docs/spec/12-performance.md).

## Docs

| Question | Start here |
|---|---|
| What is it and why? | [Idea](docs/idea/README.md) |
| What exactly must it do? | [Spec](docs/spec/README.md) |
| Which data structures and algorithms? | [Structures](docs/idea/04-data-structures.md) · [Algorithms](docs/idea/05-algorithms.md) · [CPU and SIMD](docs/idea/09-cpu-and-simd.md) · [Tricks](docs/idea/06-tricks.md) · [Papers](docs/idea/07-papers.md) |
| Why Rust, and why not a Rust and C mix? | [Language](docs/idea/03-language.md) |
| How does it compare? | [Prior art](docs/idea/02-prior-art.md) |
| How is it built, profiled and kept fast? | [Rust standards](docs/spec/14-rust-standards.md) · [Build and dev loop](docs/spec/17-build-and-dev-loop.md) · [Profiling](docs/spec/13-profiling.md) |
| What ships when? | [Releases](docs/spec/15-releases.md) |
| What is undecided? | [Open questions](docs/idea/08-open-questions.md) |

## When not to use it

- You need SQL, or a long-term system of record. RAM is the home of the data here.
- You need Hazelcast or Coherence wire compatibility.
- You need something today. Use [Valkey](https://valkey.io): it is BSD-licensed, mature, and the bar Argali is measured against.

## Built and maintained by agents

AI agents write most of the code, under rules that assume they make mistakes: a failing test before every change, human review of every change to `unsafe`, the log format, replication and transactions, and [clean-room rules](.claude/rules/clean-room.md) about which source code may be read. [`CLAUDE.md`](CLAUDE.md) is the contract. Long-term upkeep is described in the [maintenance spec](docs/spec/16-maintenance.md).

## License

[MIT](LICENSE.md). Contributions need a [DCO](https://developercertificate.org/) sign-off and no contributor license agreement.

Argali is independent and not affiliated with Redis Ltd., the Valkey project or any other project named here. Redis is a registered trademark of Redis Ltd.
