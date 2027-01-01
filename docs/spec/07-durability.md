# 💾 Modes and durability

**Each namespace picks a mode, and the mode states exactly what can be lost.**

| Mode | Behaviour | What a crash can lose |
|---|---|---|
| `cache` | Evicts when full, no log | Everything on that node |
| `store` (default) | RAM plus a log flushed every second | About the last second of writes |
| `durable` | Acknowledges only after the log is flushed, on a majority of replicas when clustered | No acknowledged write, while a majority survives |
| `geo` | Active-active across regions, using CRDTs | Recent writes not yet sent to another region |

The log ships in 0.3 and `durable` in 0.5. Before that: [Q6](../idea/08-open-questions.md#gaps-and-conflicts-in-the-founding-spec).

## Rules

| ID | Rule | Src | Proof |
|---|---|---|---|
| DUR-1 | Each mode loses no more than its row says | O | Simulator: crash, partition and disk faults at every step |
| DUR-2 | Restart loads every shard in parallel from its snapshot, then replays its log | O | Recovery time against core count |
| DUR-3 | Snapshots do not fork, and keep p99.9 under 1 ms at 70% load | O | Latency benchmark during a snapshot |
| DUR-4 | A snapshot is one consistent point across all shards | P | TXN-5's constant-sum test, on restored data |
| DUR-5 | Every record and block has a checksum. A bad one is reported, never served | P | Flip every bit of a small log |
| DUR-6 | A failed flush is fatal for that log: stop acknowledging, never retry and continue | P | Simulator returns errors from flush. [Why](https://www.usenix.org/conference/atc20/presentation/rebello) |
| DUR-7 | Torn tail: drop it. Damage before the tail: stop, and repair from a replica or ask the operator | P | Simulator corrupts both |
| DUR-8 | Recovery is safe to interrupt and repeat | P | Crash during recovery |
| DUR-9 | The log holds effects, not commands, so replay is deterministic | P | State hash after replay equals the original |
| DUR-10 | File formats carry a version. A newer Argali reads every older 1.x format | P | Stored files from each release, read in CI |
| DUR-11 | A full disk refuses writes and keeps serving reads. Space freed resumes writes | P | Simulator |
| DUR-12 | Changing a namespace's mode is explicit, and says what becomes possible to lose | P | CLI test |

## What `durable` does not promise

- On a single node, the disk is the only copy. Losing it loses the data.
- It trusts the drive to honour flushes. `argali doctor` warns about drives known not to.

## Flash tiering

A switch on `store` and `durable`: keys and hot values stay in RAM, cold values move to NVMe.

| ID | Rule | Src | Proof |
|---|---|---|---|
| DUR-20 | A read of a cold value never blocks other commands on its shard | P | p99.9 of hot reads during cold reads |
| DUR-21 | Commands on one key keep their order while its value is being fetched | P | Simulator |
| DUR-22 | Losing the tiering file never loses a write that the mode promised to keep | P | Simulator deletes it |

A human reviews every change to the log format.
