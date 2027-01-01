# 🎯 Vision

> One in-memory data store that an app uses from its first unit test to its production cluster, with every feature in an MIT repository.

## Problem

| Pain | For whom |
|---|---|
| Redis runs commands on one main thread, so a 64-core machine is used by running many processes | Platform teams |
| Flash tiering and active-active are sold commercially | Anyone past one node |
| Queues, locks and rate limiters are Lua scripts, each subtly different | Application teams |
| "Is my data safe?" depends on a combination of persistence and replication settings | Everyone |
| Tests share one Redis, collide on `FLUSHALL`, and sleep to test a TTL | Developers and CI |
| Ten projects on a laptop fight over port 6379 | Developers, and agents working in parallel worktrees |

## Users

| Who | Core job |
|---|---|
| Developer | Run one command and get a Redis that belongs to this project |
| CI job or coding agent | Get an isolated, resettable, time-controllable database in milliseconds |
| Platform team | Replace several Redis processes per machine with one, and know what a crash costs |
| Library author | Embed the engine, or bind to it through a C ABI |

## Scope

RAM is the home of the data. Disk is used only for overflow and fast restarts.

| In | Out |
|---|---|
| Drop-in replacement for Redis, Valkey and Memcached | SQL, and long-term storage as a system of record |
| The features Redis sells commercially: flash tiering, active-active, durable mode | Wire compatibility with Hazelcast, Coherence or other Java grids |
| Native queue, rate limiter, lock and scheduler types | |
| Embedded library, single binary and cluster from one codebase | |

## Principles

1. **Trust before speed.** The simulator is built before the database.
2. **Say what can be lost.** A mode is a promise in one sentence, tested as such.
3. **Nothing to configure.** No config gives a working server. Everything else is optional and lives in one TOML file.
4. **One owner per key.** Shards share nothing and send messages.
5. **Few building blocks.** Six primitives carry every data type.
6. **Evidence or silence.** Benchmarks, compatibility results and simulator seeds are public.
7. **Optimized by default.** Fast Rust is the normal way to write it here, not a later pass: [Rust standards](../spec/14-rust-standards.md).

## Vocabulary

Use these words, in docs and in code.

| Word | Means |
|---|---|
| **engine** | The library that holds data and runs commands. The server wraps it |
| **shard** | One thread pinned to one core, plus the data only it may write |
| **slot** | One of the 16,384 hash slots of Redis Cluster. Owned by one node, and on that node by one shard |
| **namespace** | An isolated keyspace with its own mode, limits, settings and clock |
| **project** | A namespace as the dev server presents it: one per folder, branch or worktree |
| **mode** | `cache`, `store`, `durable` or `geo`: what a crash can lose |
| **primitive** | One of six building blocks: hash table, ordered tree, log, bitmap, vector index, timer wheel |
| **native type** | Queue, rate limiter, lock, scheduler: reached through `RAM.*` commands |
| **env** | The traits for time, disk, network and randomness. Real in production, simulated in tests |
| **seed** | The number that reproduces a simulator run exactly |

Success metrics and how they are measured: [performance spec](../spec/12-performance.md).
