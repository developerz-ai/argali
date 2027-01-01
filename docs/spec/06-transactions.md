# 🔗 Transactions

**Atomic across shards on one node, without a global lock.** Algorithm: [VLL](../idea/05-algorithms.md#transactions-across-shards).

## Rules

| ID | Rule | Src | Proof |
|---|---|---|---|
| TXN-1 | MULTI, Lua and multi-key commands are atomic across shards, ordered by a VLL-style scheduler | O | Simulator checks strict serializability |
| TXN-2 | No global lock | O | Independent transactions scale with cores |
| TXN-3 | A single-key command never enters the scheduler unless a transaction holds its key | P | Instruction count of `GET` |
| TXN-4 | No deadlock: the oldest waiting transaction can always run | P | Simulator progress check |
| TXN-5 | No other client sees a transaction half done, including snapshots and replicas | P | Simulator: sums over random transfers stay constant |
| TXN-6 | A transaction is one unit in the log: all shards' parts replay, or none do | P | Crash at every step of a multi-shard write |
| TXN-7 | `WATCH` fails the transaction if a watched key changed, including by expiry or eviction | P | Differential tests |
| TXN-8 | Multi-key commands across nodes are rejected with `CROSSSLOT`, as in Redis Cluster | O | Cluster client suites |
| TXN-9 | Cross-node transactions wait until after 1.0 | O | |

## Lua

| ID | Rule | Src | Proof |
|---|---|---|---|
| TXN-20 | A script that declares its keys locks only those keys | P | Two disjoint scripts run in parallel |
| TXN-21 | A script that touches undeclared keys still runs atomically, by widening its lock to the hash tag or the namespace | P | BullMQ suite; simulator |
| TXN-22 | The log and replicas receive the script's effects, never the script | P | Replay hash equality |
| TXN-23 | A script has limits on memory and instructions, and can be killed until its first write | P | Infinite loop test |
| TXN-24 | The sandbox exposes no file, network, clock or process access beyond the Redis API | P | Escape tests, fuzzing |

Lua is the largest piece of C we might ship. [CVE-2025-49844](https://nvd.nist.gov/vuln/detail/CVE-2025-49844) shows why TXN-24 needs fuzzing of its own.

A human reviews every change here.
