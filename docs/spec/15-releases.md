# 🚢 Releases

**A release ships when its gate passes, not on a date.**

| Release | Adds | Gate |
|---|---|---|
| 0.1 | Simulator, shard runtime, core types, `argali dev`, embedded library, test features | Differential tests clean on core types |
| 0.2 | Cross-shard transactions, Lua, streams, Memcached, built-in UI | BullMQ and the main clients pass unmodified |
| 0.3 | Log, snapshots, `store` mode, native queue, limiter, lock and scheduler | Simulated crashes never lose more than promised |
| 0.4 | Replication, cluster, live resharding, Argali Console | Jepsen-style tests pass |
| 0.5 | `durable` mode, flash tiering, JSON, sketches, time series | No acknowledged write lost in simulation |
| 0.6 | Vectors, search, semantic cache | Recall and speed match Redis |
| 1.0 | Stable file format and API | All targets met, and 3 outside production users |
| After 1.0 | `geo` mode, CRDT types, WASM, cross-node transactions | Set per feature |

Conflicts in this table, with the assumptions in use: [Q6 to Q8, Q15 to Q17](../idea/08-open-questions.md#gaps-and-conflicts-in-the-founding-spec).

## Order inside 0.1

Proposed. Each step is useful to the next.

1. Env traits and the simulator, tested on a toy service with planted bugs.
2. Shard loop, message rings, epoll backend, then io_uring.
3. Memory crate and hash table.
4. RESP parser, strings, TTL. First benchmark and first profile.
5. Differential test harness against Valkey.
6. Ordered tree, then hashes, lists, sets, sorted sets.
7. Scheduler core for multi-key commands ([Q7](../idea/08-open-questions.md#gaps-and-conflicts-in-the-founding-spec)), pub/sub.
8. Namespaces, `argali dev`, `argali run`, fake clock, fault injection.
9. Embedded library and the C ABI.

## Rules

| ID | Rule | Src | Proof |
|---|---|---|---|
| REL-1 | A release ships when its gate passes, not on a date | O | The release job runs the gate |
| REL-2 | MIT, with every feature in the open repository. No enterprise edition and no contributor license agreement, only a DCO sign-off | O | DCO check |
| REL-3 | From 1.0: semantic versioning over commands, replies, config keys, CLI flags, `--json` output, the C ABI, file formats and the replication protocol | P | Compatibility jobs against the last release |
| REL-4 | Before 1.0, any release may break. Each break is listed with its migration | P | Changelog check |
| REL-5 | Data written by any 1.x release opens in every later 1.x release | P | DUR-10 |
| REL-6 | Security fixes go to the current and previous minor release | P | Maintenance policy |

[MIT](../../LICENSE.md). MIT alone or with Apache-2.0 is still open: [Q2](../idea/08-open-questions.md#blocking-a-public-launch).
