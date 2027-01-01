# 🧱 Data structures

**Six primitives carry every type.** This page lists the candidates for each, the current pick, and why. A pick is a hypothesis until its benchmark has run. What the primitives must guarantee is in the [spec](../spec/03-memory-primitives.md).

| Primitive | Carries |
|---|---|
| [Hash table](#hash-table) | The keyspace, hashes, sets, the member index of sorted sets |
| [Ordered tree](#ordered-tree) | Sorted sets, streams, lists, geo, secondary indexes |
| [Log](#log) | Durability, replication, cold values, change feeds |
| [Bitmap](#bitmap) | Integer sets, `SETBIT` strings, search postings, slot ownership |
| [Vector index](#vector-index) | Vector search, semantic cache |
| [Timer wheel](#timer-wheel) | TTL, queue visibility timeouts, lock leases, schedules |

## Hash table

The most important structure: almost every command starts here.

**Pick: extendible hashing in segments with cache-line buckets, in the style of [Dash](https://arxiv.org/abs/2003.07302).** A full segment splits alone, so there is never a whole-table rehash.

| Candidate | Good | Why not first |
|---|---|---|
| **Dash-style segments** | Growth cost is one segment; high fill through neighbour and stash buckets; one-byte fingerprints avoid most key compares | Designed for persistent memory. The DRAM gain must be measured |
| [Swiss table](https://abseil.io/about/design/swisstables) | Superb lookups, 16 tags per SIMD compare, already Rust's `HashMap` | Doubles in one step: a latency spike and two copies in memory |
| Valkey's [bucket chains](https://valkey.io/blog/new-hash-table/) | One 64-byte bucket, seven entries, proven | Needs incremental rehash: two tables live during growth |
| Cuckoo | Lookups touch two buckets | Inserts at high fill move many entries |
| Robin Hood | Simple, short probes | Deletes and growth shift or rehash everything |

Design notes:

- **A bucket is one cache line.** Tag compare by SIMD, then at most one key compare in the common case.
- **Entry size decides the memory target.** A 64-byte bucket of seven is 9.1 bytes per entry when full, before any key or value. Beating Valkey by 30% must come mostly from the entry: inline small keys and values, no separate header, TTL stored only when present.
- **Strings of a few bytes live inside the entry.** Longer ones store length, a short prefix and a handle, as in [Umbra](https://db.in.tum.de/~freitag/papers/p29-neumann-cidr20.pdf). The prefix settles most compares without following the handle.
- **Handles, not pointers.** A 32 or 40-bit arena index is smaller than a pointer, survives relocation, and can be checked.
- **`SCAN` must survive splits.** It [guarantees](https://valkey.io/commands/scan/) to return every element present for the whole iteration. If the directory is indexed by the **high** bits of the hash, a split leaves both halves next to each other. A cursor that is "the next hash prefix" then stays valid through any number of splits.
- **Seeded hash.** An unseeded one lets a client pick colliding keys. The seed comes from the env, so simulator runs stay deterministic.
- **Per-segment metadata** holds eviction state and a snapshot version, so neither costs bytes per key.

Open: whether a hash slot should be a contiguous range of the table ([Q11](08-open-questions.md)).

## Ordered tree

**Pick: a B+ tree with subtree counts.** Counts give `ZRANK` and `ZRANGE` by index in O(log n).

| Candidate | Good | Why not first |
|---|---|---|
| **Counted B+ tree** | Few cache misses, dense leaves, fast range scans | Counts must be updated up the path on every insert |
| Skip list | Simple, what Redis uses | One node per entry. Dragonfly [measured](https://www.dragonflydb.io/blog/dragonfly-new-sorted-set) about 37 bytes of overhead per entry against 2 to 3 for its B+ tree |
| [Adaptive radix tree](https://db.in.tum.de/~leis/papers/ART.pdf) | Excellent for string keys | Rank queries and float scores need extra work |
| Bw-tree, Masstree | Latch-free across cores | We have one writer per shard, so we would pay for nothing |

Three uses of one tree:

| Use | Key | Trick |
|---|---|---|
| Sorted set, geo | `(score, member)` | A hash table maps member to score. Order scores by bits after mapping to a sortable integer, so compares are integer compares |
| Stream | `(milliseconds, sequence)` | Appends always hit the last leaf: fill it completely instead of splitting in half. Delta-encode IDs inside a leaf |
| List | Position, not stored | Counts alone locate index `i`. `LINSERT` and `LINDEX` become O(log n) |

## Log

**Pick: one append-only, checksummed, segmented log per shard.**

| Part | Choice | Why |
|---|---|---|
| Record | Length, CRC32C, shard sequence, transaction ID, effect | A torn tail is detected, never replayed |
| Content | **Effects, not commands** | `INCRBYFLOAT`, `SPOP` and Lua replay to the same bytes |
| Segment | Fixed size, preallocated, reused | File metadata does not change on the write path |
| Write | Group commit with direct I/O | One flush covers every command in the batch |
| Cold values | A second value log, keys stay in RAM | [WiscKey](https://www.usenix.org/conference/fast16/technical-sessions/presentation/lu)'s split: garbage collection moves values, never keys |

Alternative to measure for tiering: one hybrid log that updates in place at the hot end and appends at the cold end ([F2](https://arxiv.org/abs/2305.01516), from the FASTER line).

## Bitmap

Two structures, because Redis bitmaps are strings.

| Need | Structure |
|---|---|
| `SETBIT`, `BITCOUNT`, `BITFIELD` on a string | Chunked byte string. Absent chunks read as zero, so setting bit 4 billion on an empty key does not allocate 512 MB. `GET` still returns exact bytes |
| Integer sets, search postings, filters | [Roaring](https://arxiv.org/abs/1709.07821): array, bitmap or run container for each block of 65,536 values |

## Vector index

| Candidate | Good | Cost | Use |
|---|---|---|---|
| Flat scan with SIMD | Exact, no build | Linear | Default for small sets, and the recall oracle in tests |
| [HNSW](https://arxiv.org/abs/1603.09320) | High recall, incremental inserts | Graph links in RAM, random access | **Pick** for RAM |
| Vamana, the DiskANN graph | Built for NVMe | Harder updates | With tiering |
| [RaBitQ](https://arxiv.org/abs/2405.12497) codes | About one bit per dimension, with an error bound | Re-rank with full vectors | Under either graph |

Filtered search is the hard part: [ACORN](https://arxiv.org/abs/2403.04871) keeps a denser graph so that a filter does not disconnect it.

## Timer wheel

**Pick: a [hierarchical timing wheel](https://blog.acolyer.org/2015/11/23/hashed-and-hierarchical-timing-wheels/) per shard.** O(1) insert, amortized O(1) expiry, no sorting.

- **Entries may be stale.** Changing a TTL inserts a new timer and leaves the old one. When a timer fires, check the deadline stored with the key.
- **Bound the garbage.** A client that runs `EXPIRE` in a loop must not grow the wheel: past a ratio of stale to live, rebuild the slot.
- **Reads still check the deadline.** An expired key is never returned, even if its timer has not fired.
- Redis samples random keys to find expired ones. The wheel finds exactly the due ones.

## How each type is stored

Small collections are one compact block; large ones graduate to a primitive. Thresholds are ours to tune, except where `OBJECT ENCODING` is checked by clients.

| Type | Small | Large |
|---|---|---|
| String | Integer, or inline bytes | Arena block; chunked when sparse or very large |
| Hash | Packed field-value block | Hash table |
| List | Packed block | Counted tree of packed blocks |
| Set | Sorted integers, or packed block | Roaring for integers, hash table otherwise |
| Sorted set | Packed block sorted by score | Counted tree plus hash table |
| Stream | Packed block | Tree by ID, one delta-encoded block per leaf; groups hold a pending tree |
| Geo | Sorted set | Same, with a 52-bit geohash as the score |
| HyperLogLog | String, sparse encoding | String, 16,384 six-bit registers |
| Queue | Packed block | Tree by `(priority, sequence)`, plus the wheel for delays and timeouts |
| Rate limiter | 16 bytes: one timestamp and the limit | Same |
| Lock | Owner, fencing token, deadline | Same, plus the wheel |
| Scheduler | Timer wheel entry | Ordered tree by time for anything past the wheel's range |
| JSON | Packed binary tree | Tree with interned field names |
| Time series | Compressed chunk | Tree of chunks by time |
| Bloom, Cuckoo, Count-Min, Top-K, t-digest | Flat array | Scaled chain of arrays |

## Supporting structures

| Structure | Where | Why |
|---|---|---|
| SPSC ring per pair of cores | Messages between shards | One writer and one reader, so no contended atomics. Allocate lazily: 64 cores have 4,032 directed pairs |
| Slab with size classes | Values and nodes | Low fragmentation; a freed block is reused by the same shard |
| Batched remote free list | Memory freed by another core | [snmalloc](https://github.com/microsoft/snmalloc)'s idea: return blocks to their owner in batches |
| Ghost queue of fingerprints | Eviction | Remembers recently evicted keys at a few bytes each |
| [Space-saving or HeavyKeeper](https://www.usenix.org/conference/atc18/presentation/gong) sketch | Hot key detection, Top-K | Fixed memory, constant time per command |
| [HDR histogram](https://github.com/HdrHistogram/HdrHistogram) per shard | Latency percentiles | Fixed memory, merged on read |
| Seqlock or [left-right](https://docs.rs/left-right) cell | Hot key copies, routing tables | Readers write nothing shared |
| Copy-on-write segment references | `argali fork`, snapshots | A fork shares segments until one side writes |
