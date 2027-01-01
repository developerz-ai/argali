# 🏛️ Architecture

**The engine is a library. The server is a thin wrapper around it.**

```
  RESP2 · RESP3 · Memcached · HTTP admin          C ABI · Rust · Node · Python
                    │                                        │
  ┌─────────────────▼──────────────────┐                     │
  │ server    listeners, TLS, ACL,     │                     │
  │           CLI, config, built-in UI │                     │
  └─────────────────┬──────────────────┘                     │
  ┌─────────────────▼────────────────────────────────────────▼───┐
  │ engine                                                       │
  │   scheduler      orders work that spans shards               │
  │   shard 0  ◄──►  shard 1  ◄──►  …  shard N    messages only  │
  │   types          strings, hashes, streams, queue, lock …     │
  │   primitives     hash · tree · log · bitmap · vector · wheel │
  └─────────────────────────────┬────────────────────────────────┘
  ┌─────────────────────────────▼────────────────────────────────┐
  │ env traits       Clock · Disk · Net · Rng                    │
  │   real: io_uring, epoll, kqueue      test: simulator         │
  └──────────────────────────────────────────────────────────────┘
```

Redrawn from the text, because the original diagram was lost: [Q18](../idea/08-open-questions.md#gaps-and-conflicts-in-the-founding-spec).

## Rules

The first five are expensive to change later.

| ID | Rule | Src | Proof |
|---|---|---|---|
| ARC-1 | Time, disk, network and randomness sit behind traits, so the whole system runs inside a simulator | O | The same seed gives the same state hash twice; a lint bans direct calls |
| ARC-2 | Every key, or each part of a split large key, has one shard that owns its writes. Other cores send it a message | O | No shared mutable state between shards compiles; simulator ownership check |
| ARC-3 | Transactions across shards are ordered by a VLL-style scheduler, so they stay atomic without a global lock | O | [Transactions](06-transactions.md) |
| ARC-4 | A namespace costs a few KB, so thousands can exist at once | O | Test: 10,000 idle namespaces, measured bytes each |
| ARC-5 | All data types are built from six primitives: hash table, ordered tree, log, bitmap, vector index, timer wheel | O | Review: a type adds no new storage structure |
| ARC-6 | The engine does not depend on the server. It opens no sockets and reads no config files | P | Crate graph check |
| ARC-7 | Per-shard state of a namespace is created on its first key, not when the namespace is created | P | ARC-4's test on 64 shards |
| ARC-8 | One TOML file holds all configuration. Every setting has a working default | O | The server starts with no file |

## Crates

Proposed. Dependencies point down only.

| Crate | Holds | `unsafe` |
|---|---|---|
| `server` | Listeners, TLS, ACL, CLI, UI | No |
| `capi` | C ABI and bindings | FFI |
| `engine` | Shards, scheduler, namespaces, modes | No |
| `types` | Commands and data types | No |
| `proto` | RESP and Memcached parsing | No |
| `cluster` | Raft metadata, replication, slot moves | No |
| `script` | Lua | FFI |
| `prim` | The six primitives | No |
| `mem` | Arenas, slabs, handles, raw table | Memory |
| `simd` | Kernels and CPU dispatch | SIMD |
| `env` | The traits | No |
| `env-real` | io_uring, epoll, kqueue, files | I/O |
| `sim` | The simulator | No |

Names on crates.io are blocked by [the name question](../idea/08-open-questions.md#the-name).
