# 📚 Papers

Read before designing in that area. "We use" is a plan, not a result.

| Area | Paper | We use |
|---|---|---|
| Hashing | [Dash: Scalable Hashing on Persistent Memory](https://arxiv.org/abs/2003.07302), VLDB 2020 | Segment splits, stash buckets, fingerprints |
| Hashing | [Swiss Tables design notes](https://abseil.io/about/design/swisstables) | Tag groups and SIMD probing |
| Lookup | [Asynchronous Memory Access Chaining](https://www.vldb.org/pvldb/vol9/p252-kocberber.pdf), VLDB 2015 | Overlapping cache misses across requests |
| Trees | [The Adaptive Radix Tree](https://db.in.tum.de/~leis/papers/ART.pdf), ICDE 2013 | Candidate for string-ordered data |
| Strings | [Umbra](https://db.in.tum.de/~freitag/papers/p29-neumann-cidr20.pdf), CIDR 2020 | Short strings inline, prefix beside the pointer |
| Strings | [FSST](https://www.vldb.org/pvldb/vol13/p2649-boncz.pdf), VLDB 2020 | Random-access string compression |
| Bitmaps | [Roaring Bitmaps](https://arxiv.org/abs/1709.07821) | Integer sets and postings |
| Bitmaps | [Faster Population Counts Using AVX2](https://arxiv.org/abs/1611.07612) | `BITCOUNT` without AVX-512 |
| Parsing | [Parsing Gigabytes of JSON per Second](https://arxiv.org/abs/1902.08318) | Two-stage SIMD parsing |
| Eviction | [S3-FIFO](https://junchengyang.com/publication/sosp23-s3fifo.pdf), SOSP 2023 | The eviction policy |
| Eviction | [SIEVE](https://www.usenix.org/conference/nsdi24/presentation/zhang-yazhuo), NSDI 2024 | Simpler fallback |
| Eviction | [TinyLFU](https://arxiv.org/abs/1512.00727) | Hit-ratio reference |
| Timers | [Hashed and Hierarchical Timing Wheels](https://blog.acolyer.org/2015/11/23/hashed-and-hierarchical-timing-wheels/) (summary) | TTL, leases, schedules |
| Allocation | [Mesh](https://arxiv.org/abs/1902.04738), PLDI 2019 | Compaction ideas |
| Transactions | [VLL](https://www.cs.umd.edu/~abadi/papers/vldbj-vll.pdf), VLDB Journal 2015 | Cross-shard ordering |
| Snapshots | [CALC](https://par.nsf.gov/servlets/purl/10156629), SIGMOD 2016 | Consistent cut without stopping |
| Snapshots | [Consistent Snapshot Algorithms compared](https://arxiv.org/abs/1810.04915) | Choosing between them |
| Storage | [WiscKey](https://www.usenix.org/conference/fast16/technical-sessions/presentation/lu), FAST 2016 | Keys in RAM, values in a log |
| Storage | [From FASTER to F2](https://arxiv.org/abs/2305.01516) | Hot and cold logs for skewed loads |
| Crash safety | [Can Applications Recover from fsync Failures?](https://www.usenix.org/conference/atc20/presentation/rebello), ATC 2020 | Treat a failed flush as fatal |
| Crash safety | [All File Systems Are Not Created Equal](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/pillai), OSDI 2014 | Never rely on write order |
| Crash safety | [Protocol-Aware Recovery](https://www.usenix.org/conference/fast18/presentation/alagappan), FAST 2018 | Repair corruption from replicas |
| Consensus | [Raft](https://raft.github.io/raft.pdf) and [Ongaro's thesis](https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf) | Cluster metadata |
| Simulation | [FoundationDB](https://www.foundationdb.org/files/fdb-paper.pdf), SIGMOD 2021 | Build the simulator first |
| Active-active | [Delta State Replicated Data Types](https://arxiv.org/abs/1603.01529) | Ship changes, not state |
| Active-active | [Hybrid Logical Clocks](https://cse.buffalo.edu/tech-reports/2014-04.pdf) | Ordering across regions |
| Locks | [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) | Fencing tokens |
| Sketches | [HeavyKeeper](https://www.usenix.org/conference/atc18/presentation/gong), ATC 2018 | Top-K and hot keys |
| Sketches | [t-digest](https://arxiv.org/abs/1902.04023) · [Cuckoo filter](https://www.cs.cmu.edu/~dga/papers/cuckoo-conext2014.pdf) · [Split block Bloom](https://arxiv.org/abs/2101.01719) | 0.5 types |
| Time series | [Gorilla](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf), VLDB 2015 · [ALP](https://ir.cwi.nl/pub/33334), SIGMOD 2024 | Chunk compression |
| Vectors | [HNSW](https://arxiv.org/abs/1603.09320) · [RaBitQ](https://arxiv.org/abs/2405.12497) · [ACORN](https://arxiv.org/abs/2403.04871) | 0.6 index, codes, filters |
| Measuring | [Coz: Causal Profiling](https://arxiv.org/abs/1608.03676), SOSP 2015 | Which code is worth speeding up |
| Measuring | [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/), CACM 2013 | Why p99.9 is the target |
| Hardware | [What Every Programmer Should Know About Memory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf) | Background for everyone |
