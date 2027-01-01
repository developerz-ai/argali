# 🔭 Prior art

**Know every competitor; read the source of only some.** As of 2027-01-01. Refresh with [`/upstream`](../../.claude/commands/upstream.md), on the cadence in the [maintenance spec](../spec/16-maintenance.md).

## The field

| Project | Latest | Licence | Shape | Source readable by agents? |
|---|---|---|---|---|
| [Valkey](https://github.com/valkey-io/valkey) | 9.2.2, 2026-12-09 | BSD-3-Clause | C. One thread runs commands, I/O threads parse and write | **Yes** |
| [Redis](https://redis.io/legal/licenses/) | 8.12.2, 2026-12-08 | 7.2 and older BSD-3; 7.4 RSALv2 or SSPLv1; 8+ adds AGPLv3 | C. Same lineage | **Only 7.2 and older** |
| [Dragonfly](https://www.dragonflydb.io/docs/about/license) | 2.2.3, 2026-12-31 | Since 2.1 its own source-available licence (DSAL), capped at 100 vCPUs in production; older releases BSL 1.1 | C++. Shared-nothing threads | **No** |
| [Garnet](https://github.com/microsoft/garnet) | 2.2.15, 2026-12-08 | MIT | C#. Shared memory, tiered Tsavorite storage | Yes |
| [Kvrocks](https://github.com/apache/kvrocks) | 2.17.0, 2026-09-19 | Apache-2.0 | C++ on RocksDB, disk first | Yes |
| [KeyDB](https://github.com/Snapchat/KeyDB) | last push 2026-10 | BSD-3-Clause | C. Multithreaded Redis fork | Yes |
| [Memcached](https://github.com/memcached/memcached) | active | BSD-3-Clause | C. Multithreaded cache, flash through extstore | Yes |

Versions and licences were read from each repository or its licence page. Recheck with:

```bash
gh api repos/valkey-io/valkey/releases/latest --jq '.tag_name + " " + .published_at'
gh api repos/valkey-io/valkey --jq .license.spdx_id
```

### Modules follow the same split

| Feature | Readable, BSD-3-Clause | Do not read |
|---|---|---|
| Bloom filters | [valkey-bloom](https://github.com/valkey-io/valkey-bloom) | RedisBloom (also Cuckoo, Count-Min, Top-K, t-digest) |
| JSON | [valkey-json](https://github.com/valkey-io/valkey-json) | RedisJSON |
| Search and vectors | [valkey-search](https://github.com/valkey-io/valkey-search) | RediSearch |
| Time series | none found | RedisTimeSeries |

The founding spec bans Redis 7.4 and later. Redis 8 [ships the modules as part of itself](https://redis.io/legal/licenses/) under the same licences, so the same ban is proposed for them (`COM-9`).

### Documentation has a licence as well

- Current Redis docs are [CC BY-NC-SA 4.0](https://github.com/redis/docs/blob/main/LICENSE), with older parts under CC BY-SA 4.0. [valkey-doc](https://github.com/valkey-io/valkey-doc) is CC BY-SA 4.0.
- Read them for behaviour. **Never paste their text** into this repo: neither licence is MIT-compatible.

## What to take, what to avoid

| Project | Take | Avoid |
|---|---|---|
| Valkey | [Cache-line buckets](https://valkey.io/blog/new-hash-table/) with seven entries each; [batched prefetch](https://valkey.io/blog/unlock-one-million-rps-part2/) across parsed commands; atomic slot migration (9.0); its test suite | Command execution on one thread; `fork()` for snapshots |
| Dragonfly, from its blog and docs only | [VLL-style transactions](https://www.dragonflydb.io/blog/transactions-in-dragonfly) on shared-nothing threads; [B+ tree sorted sets](https://www.dragonflydb.io/blog/dragonfly-new-sorted-set); [fork-free snapshots](https://www.dragonflydb.io/docs/managing-dragonfly/snapshotting) | Its licence. BullMQ first [needed a mode about 50% slower than Redis](https://bullmq.io/news/101023/dragonfly-compatibility), because its scripts create keys they did not declare |
| Garnet | A hybrid log that updates hot records in place and appends cold ones; the same engine embedded and served | Managed runtime in the data path |
| Memcached | Slab classes, extstore's split of keys in RAM and values on flash | Losing everything on restart as the only mode |
| TigerBeetle, FoundationDB | Simulate first; treat disks as faulty | |

## The bar

Valkey 9.1 [reports 2.1 million requests per second](https://valkey.io/blog/valkey-9-1-delivers-improvements-in-security-performance-and-more/) on one server with 512-byte payloads, 9 I/O threads and pipelines of 10. That is the vendor's own number. Our comparison runs both servers on the same machine, the same day: [PRF-3](../spec/12-performance.md#rules).

Valkey moves. "30% less memory than Valkey" means the version current at release, not the one in this table.
