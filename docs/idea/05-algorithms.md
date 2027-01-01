# 🧮 Algorithms

**One table per concern: the pick, the runner-up, and the trap.** Structures are in [04-data-structures.md](04-data-structures.md). Binding behaviour is in the [spec](../spec/README.md).

## Fixed by compatibility

These are not ours to improve. A different choice returns different answers to the same commands. Values checked in BSD-licensed Valkey 9.2.2.

| Where | Fixed to | Consequence of changing it |
|---|---|---|
| [HyperLogLog](https://github.com/valkey-io/valkey/blob/9.2.2/src/hyperloglog.c) | MurmurHash64A with seed `0xadc83b19`, 2^14 registers of 6 bits | `PFCOUNT` differs, and values copied from Redis stop merging |
| [Geo](https://github.com/valkey-io/valkey/blob/9.2.2/src/geohash.h) | 26 steps per axis, a 52-bit score | `GEOHASH` and stored scores differ |
| [Cluster slots](https://valkey.io/topics/cluster-spec/) | CRC16 of the key or its `{tag}`, modulo 16,384 | Cluster clients route to the wrong node |
| Bit order | Bit 0 is the top bit of byte 0 | `GETBIT` after `SET` differs |
| Scripts | Lua 5.1 number and string conversion | Script results differ |
| [SCAN](https://valkey.io/commands/scan/) | Returns everything present throughout | Migration tools silently miss keys |

## Parsing and replies

| Concern | Pick | Trap |
|---|---|---|
| Find `\r\n` | SIMD scan of 16 to 64 bytes, scalar tail | Reading past the buffer end |
| Parse lengths | [SWAR](https://lemire.me/blog/2022/01/21/swar-explained-parsing-eight-digits/), eight digits at once | Accepting `+5`, `05` or overflow where Valkey does not |
| Command lookup | Perfect hash on length and a few bytes, then one compare | Case folding: `get` and `GET` are equal |
| Integer replies | Two-digit table | |
| Float replies | Shortest round-trip, then match Valkey's format exactly | `3.0` against `3`; `inf` |
| Large values | Reply holds a reference to the value, sent without a copy | The value must stay alive until the send completes |

## Lookup

| Concern | Pick | Trap |
|---|---|---|
| Hide cache misses | Batch: hash every key in the read buffer, prefetch buckets, then entries, then run | Prefetch distance is machine-specific |
| Irregular chains | [AMAC](https://www.vldb.org/pvldb/vol9/p252-kocberber.pdf)-style state machines, if plain batches stall | More bookkeeping than it saves on short chains |
| Hash function | Fast, 64-bit, seeded; candidates are XXH3, AES-based and rapidhash families | Flood resistance needs review, not only speed |

## Eviction

| Algorithm | Good | Cost | Use |
|---|---|---|---|
| **[S3-FIFO](https://junchengyang.com/publication/sosp23-s3fifo.pdf)** | Small queue filters keys seen once; hits only bump a counter | Ghost queue memory | **Pick** |
| [SIEVE](https://www.usenix.org/conference/nsdi24/presentation/zhang-yazhuo) | Simpler still, no ghost queue | Weaker against scans | Fallback if the ghost queue costs too much |
| [W-TinyLFU](https://arxiv.org/abs/1512.00727) | Excellent hit ratio | Sketch update per access | Benchmark reference |
| Sampled LRU or LFU | What [Redis and Valkey](https://valkey.io/topics/lru-cache/) do | Random memory reads per eviction | Oracle for hit ratio |

- Accept every `maxmemory-policy` name. Redis itself approximates LRU, so the exact victim is not part of the contract; respecting `volatile-*` and `noeviction` is.
- **Queues need `noeviction`.** BullMQ [requires it](https://docs.bullmq.io/guide/going-to-production).
- Evict by size as well as count. One large value can be worth ten thousand small ones.

## Expiry

Timer wheel for due keys, plus a check on every read. Spread the work: cap expiries per loop turn, so a million keys set to expire at the same second do not stall the shard.

In replicas, only the primary decides that a key has expired and sends the deletion. Two clocks never decide independently.

## Snapshots without fork

| Approach | Extra memory | Verdict |
|---|---|---|
| `fork()` and copy-on-write | Up to a full copy under heavy writes, and page-table copy pauses | No |
| **Versioned segments** | One buffer per shard | **Pick.** Start at version V. Before changing a segment older than V, write it out first |
| [CALC](https://par.nsf.gov/servlets/purl/10156629) | A second copy of changed records | Runner-up; useful for a cut across shards |
| [Others compared](https://arxiv.org/abs/1810.04915) | | |

A consistent cut across shards needs one barrier: every shard adopts version V at the same point in the transaction order.

## Transactions across shards

**[VLL](https://www.cs.umd.edu/~abadi/papers/vldbj-vll.pdf):** instead of a lock table, each key carries two small counters, and each shard keeps one queue of transactions in global order.

1. Take a sequence number and raise counters on every key, on every shard involved.
2. If no earlier transaction holds any of them, run now.
3. Otherwise wait in the queue. The head of the queue can always run, so there is no deadlock.
4. Under contention, selective contention analysis scans the queue for later transactions that are safe to run early.

| Case | Path |
|---|---|
| One key | No transaction at all |
| Many keys, one shard | Runs in one turn of the loop |
| Many keys, many shards | VLL |
| Lua with undeclared keys | Falls back to a lock on the hash tag, then the whole namespace. BullMQ depends on this |

## Hot keys

1. Detect: a fixed-size sketch per shard, decayed every second.
2. Copy: publish a read-only copy to every core.
3. Invalidate: **a write is acknowledged only after every core has dropped its copy.** Otherwise a client can read old data after its own write.
4. Retire the copy when the key cools or is written often. Hot writes cannot be helped by copies; batch them instead.

## Durability

| Concern | Pick | Source of the lesson |
|---|---|---|
| Flush | Group commit; one flush per batch | |
| Flush failure | Stop using the log and fail over | [Rebello et al.](https://www.usenix.org/conference/atc20/presentation/rebello): retrying can report success for lost data |
| Crash ordering | Checksums and sequence numbers, no reliance on file-system order | [Pillai et al.](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/pillai) |
| Corrupt record in the middle | Repair from a replica; never truncate what may be acknowledged | [Protocol-aware recovery](https://www.usenix.org/conference/fast18/presentation/alagappan) |
| Recovery | One task per shard: load snapshot, replay log | |

## Cluster

| Concern | Pick | Trap |
|---|---|---|
| Metadata | [Raft](https://raft.github.io/raft.pdf) with pre-vote, check-quorum and learners | A returning node forcing elections; leases that trust clocks |
| Data, `cache` and `store` | Asynchronous log shipping | Failover can lose writes, as [Jepsen shows](https://jepsen.io/analyses/redis-raft-1b3fbf6) for Redis designs |
| Data, `durable` | Acknowledge after a majority has flushed | A flush is not a receipt: replicas must flush before they answer |
| Slot move | Snapshot the slot, stream changes, stop briefly, switch owner through Raft | Both nodes accepting writes |
| Old primary | An epoch on every write; a stale epoch is refused | A paused primary waking up |

## Active-active

[Delta-state CRDTs](https://arxiv.org/abs/1603.01529) ordered by [hybrid logical clocks](https://cse.buffalo.edu/tech-reports/2014-04.pdf).

| Type | CRDT |
|---|---|
| String | Last writer wins |
| Counter | One increment and one decrement total per region |
| Set, hash fields | Observed-remove set without tombstones, using version vectors |
| Sorted set | Observed-remove set, plus a mergeable score |
| List, stream | To be designed |

Locks, rate limits and unique queues cannot be merged without weakening them. In `geo` they have one home region.

## Native types

| Type | Algorithm | Trap |
|---|---|---|
| Queue | Visibility timeout on the timer wheel; acknowledge, retry with backoff, dead-letter after n | Delivery is **at least once**. Say so; never claim exactly once |
| Rate limiter | [GCRA](https://brandur.org/rate-limiting): one timestamp per key gives a smooth limit with bursts | Use the shard clock, never the client's |
| Lock | Lease plus a [fencing token](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) that only grows | Without the token, a paused client writes after its lease ended. The token must survive failover, so locks need `durable` for real safety |
| Scheduler | Wheel for the near future, tree for the far; next run computed from the planned time | Daylight saving, and missed runs after a pause: skip, run once, or catch up, chosen per job |

## Sketches

| Command family | Algorithm | Note |
|---|---|---|
| Bloom | [Split-block](https://arxiv.org/abs/2101.01719): one cache line per lookup | Slightly more bits for the same error |
| Cuckoo | [Cuckoo filter](https://www.cs.cmu.edu/~dga/papers/cuckoo-conext2014.pdf) | Deleting something never added corrupts it |
| Count-Min | Conservative update | Cannot be combined with decrements |
| Top-K | [HeavyKeeper](https://www.usenix.org/conference/atc18/presentation/gong) | Shared with hot key detection |
| t-digest | [Merging digest](https://arxiv.org/abs/1902.04023) | Most accurate at the tails |

## Time series

Timestamps as delta of delta, values by XOR, as in [Gorilla](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf). [ALP](https://ir.cwi.nl/pub/33334) for closed chunks that began as decimals. Compact when a chunk closes, not on every insert.

## Search and vectors

| Concern | Pick |
|---|---|
| Postings | Roaring or delta-coded blocks, with skip data |
| Ranking | BM25, skipping blocks that cannot reach the top k |
| Terms and prefixes | Finite-state transducer, rebuilt per segment |
| Vectors | HNSW over quantized codes, re-ranked with full vectors |
| Semantic cache | Vector lookup with a distance limit, plus the exact prompt hash first |

[Tantivy](https://github.com/quickwit-oss/tantivy) is MIT and Rust: read it first, and decide whether to use or learn from it.

## Compression

| Data | Pick | When |
|---|---|---|
| Short strings with shared patterns | [FSST](https://www.vldb.org/pvldb/vol13/p2649-boncz.pdf): each string decompresses alone | Measured on real keys first |
| Values on flash, snapshots | LZ4 for speed, Zstandard with a trained dictionary for size | Never on the write path of a hot key |
| Integers in blocks | Delta plus bit packing | Streams, postings, time series |
