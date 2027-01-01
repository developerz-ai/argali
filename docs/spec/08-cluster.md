# 🌐 Cluster

**Existing Redis Cluster clients work unchanged, and clients without cluster support work too.**

| Topic | Design |
|---|---|
| Sharding | The same 16,384 hash slots as Redis Cluster |
| Routing | Cluster clients get redirects. Other clients connect to any node, which forwards for them |
| Metadata | Slot ownership and membership live in a Raft group of 3 or 5 nodes |
| Replication | `cache` and `store` asynchronously, `durable` by majority |
| Failover | Automatic. In `cache` and `store`, writes not yet replicated can be lost |
| Resharding | Slots move live and switch owner atomically |
| Large keys | Big sets and sorted sets can split across cores on one node |
| Joining | `argali join <host>`, then automatic rebalancing |

## Rules

| ID | Rule | Src | Proof |
|---|---|---|---|
| CLU-1 | Existing Redis Cluster clients work unchanged | O | Cluster suites of the main clients |
| CLU-2 | A client without cluster support can connect to any node | O | Plain client against every node |
| CLU-3 | A slot has at most one node accepting writes at any time | P | Simulator and Jepsen-style tests |
| CLU-4 | Every write carries the owner's epoch. A node with an old epoch is refused | P | Pause a primary, fail over, resume it |
| CLU-5 | `durable` loses no acknowledged write while a majority survives | O | Jepsen-style tests |
| CLU-6 | Moving a slot loses no write and returns no wrong "not found" | P | Move slots under load, in the simulator |
| CLU-7 | p99.9 stays under 1 ms at 70% load during resharding | O | Benchmark |
| CLU-8 | If the Raft group loses its majority, data nodes keep serving the slots they own. Only ownership changes stop | P | Simulator. Needs owner review: it trades safety margins against availability |
| CLU-9 | A replica that fell behind resynchronizes without stopping the primary | P | Simulator with a slow replica |
| CLU-10 | A command on a split large key gives the same reply as on an unsplit one | P | Differential tests with a tiny split threshold |
| CLU-11 | Rolling upgrades work between neighbouring minor versions | P | Mixed-version cluster in CI |

CLU-8 and CLU-3 pull against each other: a primary cut off from Raft must stop accepting `durable` writes once another node could have been elected. The exact rule needs a design review before 0.4.

## Active-active, after 1.0

`geo` mode uses CRDTs: [candidates](../idea/05-algorithms.md#active-active). Locks, rate limiters and unique queues keep one home region.

A human reviews every change to replication.
