# ⚙️ CPU, caches and SIMD

**Move less data, touch fewer lines, then vectorize.** Order matters: a SIMD loop over scattered data loses to a scalar loop over compact data. Every trick also has a row in [06-tricks.md](06-tricks.md). How to find the line that matters: [profiling spec](../spec/13-profiling.md).

## The budget

At 3 GHz, one core serving 1 million commands per second has 3,000 cycles for each. At 5 million it has 600.

| Event | Rough cost | Share of a 600-cycle budget |
|---|---|---|
| L1 hit | 4 to 5 cycles | under 1% |
| L2 hit | about 15 cycles | 2 to 3% |
| Branch mispredicted | 15 to 20 cycles | 3% |
| L3 hit | 40 to 70 cycles | about 10% |
| Line held by another core, same L3 | about [20 ns](https://web.archive.org/web/20250103092930/https://www.anandtech.com/show/21524/the-amd-ryzen-9-9950x-and-ryzen-9-9900x-review/3) on Zen 5 | 10% |
| Line held by another core, large server chip | [59 ns on average](https://chipsandcheese.com/p/core-to-core-latency-data-on-large-systems) within a Sapphire Rapids socket; 48 ns on Graviton 3 | 25 to 30% |
| Line held by a core on the other socket | 138 ns on average, same source, Sapphire Rapids | 70% |
| DRAM | about 100 ns | **50%** |
| System call | hundreds of cycles | most of it |

Orders of magnitude, not promises. Measure on the benchmark machine and replace them.

Two DRAM misses spend the whole budget. So: **one miss to find a key, zero for a small value, and no system call per command.**

## Data locality

| Rule | How | Check |
|---|---|---|
| One lookup, one line | Tags and entries share a 64-byte bucket; small values sit inside the entry | LLC misses per `GET` |
| Split hot from cold | Access bits and deadlines next to the tags; statistics, names and config elsewhere | `pahole` |
| Dense where you scan | Tags, scores and IDs in their own arrays (structure of arrays) | Lines touched per scan |
| Together where you point-read | Key, value and metadata in one block (array of structures) | Lines touched per read |
| Indexes, not pointers | 32-bit handles into an arena: twice as many per line, and relocatable | Bytes per entry |
| Allocate together what is used together | One slab page per size class and shard; leaves of one tree close to each other | Misses per range scan |
| Keep writers apart | Two cores never write the same line, nor adjacent lines | `perf c2c` |
| Space by 128 bytes, not 64 | Some x86 chips prefetch lines in pairs; some Arm chips use 128-byte lines | Two-thread increment test |
| Avoid large power-of-two strides | They land in the same cache set and evict each other | Throughput against stride |
| Do not cross a line or page | Align buckets to 64 bytes; align vectors to their size | Split-load counters |
| Recycle warm memory | Last freed, first reused, per shard | L2 misses on writes |
| Bypass the cache for bulk output | Streaming stores for snapshot buffers, so they do not evict live data | L3 misses of other work |

### TLB

A 2,048-entry TLB covers 8 MB with 4 KB pages and 4 GB with 2 MB pages. Random lookups in a large table miss it on almost every access.

- Use `madvise(MADV_HUGEPAGE)` on the table and large slabs only. The kernel docs [describe the trade](https://docs.kernel.org/admin-guide/mm/transhuge.html): fewer misses, but bigger page-fault spikes and wasted memory on sparse regions.
- The dev profile uses none, or the 10 MB idle target is gone.
- Redis users turn huge pages off because `fork()` then copies 2 MB at a time. Argali never forks, so that reason does not apply.

### NUMA and core placement

| Rule | Why |
|---|---|
| A shard allocates its own memory, on its own core | Linux places a page on the node that first touches it |
| Pin shards; one per physical core at first | Two shards on one core share L1 and L2. Measure before using hyper-threads |
| Prefer messages between cores that share an L3, and never cross sockets by default | 20 ns, against about 60 within a large chip and 140 between sockets |
| Connections land on the shard that serves them | [Receive steering](https://docs.kernel.org/networking/scaling.html), `SO_REUSEPORT`, and moving a connection whose keys live elsewhere |
| NIC queue, interrupt and shard on one node | Packets arrive in the right L3 |

## SIMD by job

All paths have a scalar twin. The twin is the test oracle and the fallback.

| Job | x86-64 | Arm64 | Expected shape of the win |
|---|---|---|---|
| Find `\r\n`, split arguments | `cmpeq` + `movemask`; AVX-512 compares straight into a mask | `cmeq` + `shrn` to a 64-bit mask | Bytes per cycle on pipelines |
| Probe bucket tags | Same, 16 tags at once | Same | One compare instead of a loop |
| Parse digits | SWAR on 8 bytes; `maddubs` for 16 | SWAR | No branch per digit |
| Compare keys | 16 to 64 bytes at once, overlapping tail | Same | Long keys |
| `BITCOUNT` | `vpopcntq`; else [Harley-Seal on AVX2](https://arxiv.org/abs/1611.07612) | `cnt` + `addlv` | Near memory bandwidth |
| `BITOP` | `vpternlog`: three inputs in one instruction | `bsl`, `eor`, `and` | Near memory bandwidth |
| Search in a tree node | Compare all keys in a line, `popcnt` the mask | Same | No mispredicted branches |
| Filter and compact | `vpcompressb` | Table lookup with `tbl` | Scans, `SCAN ... MATCH` |
| Roaring intersection | Block compare, or bitmap `AND` with `popcnt` | Same | Search postings |
| Checksums: CRC32C, CRC64, CRC16 | `crc32`; carry-less multiply for long buffers | `crc32cd`; `pmull` | Log and snapshots |
| Hashing | `aesenc` rounds or wide multiply | `aese` or wide multiply | Short keys dominate: measure at 8 to 32 bytes |
| Vector distance | `vpdpbusd` (int8), `vdpbf16ps`, FP16 fused multiply-add | `sdot`, `udot` | The whole cost of vector search |
| JSON | [simdjson](https://arxiv.org/abs/1902.08318)'s two stages | Same | Large documents |

## What stable Rust gives us

Checked against `core::arch` for Rust 1.101, 2027-01.

| Stable | Since |
|---|---|
| SSE2 to AVX2, AES, CLMUL, CRC32, BMI, `_mm_prefetch`, `rdtscp`, streaming stores | 1.27 |
| NEON compares, `cnt`, `shrn`, `tbl`, `pmull` | 1.59 |
| Arm CRC32C | 1.80 |
| AVX-512: BW, VBMI2, VNNI, VPOPCNTDQ, BF16 | 1.89 |
| AVX-512 FP16 | 1.94 |
| Arm `sdot`, `udot` | 1.98 |

| Not on stable | Use |
|---|---|
| Arm prefetch | `asm!("prfm pldl1keep, [{x}]")` in the SIMD crate |
| Arm SVE and SVE2 | NEON; revisit when stable |
| Intel AMX tiles | AVX-512 VNNI; revisit when stable |
| Arm `wfe`; x86 `umwait`, `cldemote` | `asm!`, behind a benchmark that proves a need |

## Dispatch once, not per call

1. Detect the CPU level at startup.
2. Choose one of a few compiled copies of the **whole shard loop**: baseline, AVX2, AVX-512, and NEON on Arm.
3. Inside each copy, SIMD helpers inline completely. `#[inline(always)]` with `#[target_feature]` needs Rust 1.101.

This replaces an indirect call per operation with one per process. The price is binary size, which has a target: measure it.

- Simulator and CI run every level, forced by an environment setting in test builds.
- Wide vectors can lower the clock for everything else on the core: [about 10% on Ryzen 9000, typically more on Intel](https://www.tomshardware.com/pc-components/cpus/ryzen-9000-cpus-drop-10-frequency-executing-avx-512-instructions-intel-cpus-typically-suffer-from-more-substantial-clock-speed-drops) under heavy AVX-512. Short bursts of parsing behave differently from vector search. Benchmark whole-server throughput, never the kernel alone.

## Instructions per command

| Trick | Why |
|---|---|
| Run a batch stage by stage: parse all, hash all, prefetch all, execute all, reply all | Each stage stays in the instruction cache, and misses overlap |
| Group equal commands in a batch where order allows | The branch predictor sees one target |
| Dispatch through one table indexed by command | No chain of compares |
| Mark errors and rare paths cold | The fast path stays contiguous |
| Mask instead of divide; power-of-two sizes | Division costs many times an addition |
| Conditional moves for unpredictable branches, real branches for predictable ones | `hint::select_unpredictable`, only from a profile |
| Read the clock once per loop turn | Every command in a batch sees the same time, which also makes batches deterministic |
| Profile-guided layout, then BOLT | Large servers stall on fetching instructions, not only data |
| Break dependency chains: two or four accumulators in sums and hashes | Lets the core run them in parallel |
| Avoid writing a word and reading a wider one over it | Store forwarding fails and stalls |
| Avoid `pdep` and `pext` in baseline paths | Slow on AMD before Zen 3: check [uops.info](https://uops.info/) |

## Read next

[What every programmer should know about memory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf) · [Concurrency costs](https://travisdowns.github.io/blog/2020/07/06/concurrency-costs.html) · [Abseil performance hints](https://abseil.io/fast/hints.html) · [Performance Analysis and Tuning on Modern CPUs](https://github.com/dendibakh/perf-book) · [SimSIMD](https://github.com/ashvardanian/SimSIMD) and [memchr](https://github.com/BurntSushi/memchr) for real kernels
