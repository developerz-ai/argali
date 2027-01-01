# 🧠 Memory and primitives

Guarantees only. Candidates and reasons: [data structures](../idea/04-data-structures.md).

## Memory rules

| ID | Rule | Src | Proof |
|---|---|---|---|
| MEM-1 | Each shard allocates from its own memory, on its own NUMA node | O | `numa_maps` on a two-socket host |
| MEM-2 | The hot path of `GET` and `SET` on small values makes no general-purpose heap allocation | P | Counting allocator in the test |
| MEM-3 | A memory limit covers everything: data, tables, buffers, replicas' backlog, hot key copies | P | Resident memory against the limit under load |
| MEM-4 | At the limit, `cache` evicts. Other modes refuse writes with Redis's `OOM` error and keep serving reads | P | Differential test with `noeviction` |
| MEM-5 | Memory freed by deletes returns to the system over time without a restart | P | Fill, delete 90%, measure after idle |
| MEM-6 | Client-supplied sizes are checked against limits before any allocation | P | Fuzzing with a memory cap |
| MEM-7 | Memory used per key is reported by `MEMORY USAGE` and is accurate within 10% | P | Compare the sum with the allocator |

## Primitive guarantees

| ID | Primitive | Guarantee | Src | Proof |
|---|---|---|---|---|
| MEM-10 | Hash table | No operation rehashes the whole table. One insert moves at most one segment | O | Worst insert latency at every size |
| MEM-11 | Hash table | A full cursor scan returns every key present throughout, at any growth or shrink | P | Simulator: scan while splitting and merging |
| MEM-12 | Hash table | Hashing is seeded per process, through the env | P | Collision attack test |
| MEM-13 | Ordered tree | Insert, delete, seek, rank and select are O(log n) | P | Node visits counted |
| MEM-14 | Ordered tree | Order is total and identical on every machine, including infinities and equal scores | P | Property test across platforms |
| MEM-15 | Log | A record is replayed whole or not at all | P | Truncate and flip bits at every byte |
| MEM-16 | Bitmap | The string view returns exact bytes, whatever the encoding | P | Round trip through `GET` |
| MEM-17 | Vector index | Recall is measured against an exact scan and published with the speed | P | Benchmark report |
| MEM-18 | Timer wheel | Nothing fires early. Under normal load, it fires within one tick after its deadline | P | Fake clock |
| MEM-19 | All | Same operations and seed, same state hash | P | Run twice, compare |

Techniques the founding spec asks for: [performance](12-performance.md#techniques).
