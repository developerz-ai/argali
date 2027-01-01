# 🔌 Protocols and compatibility

**Compatible means: the same commands give the same replies as Valkey, and real clients run unmodified.**

## Rules

| ID | Rule | Src | Proof |
|---|---|---|---|
| COM-1 | RESP2 and RESP3 from 0.1, Memcached from 0.2 | O | Client suites |
| COM-2 | 100% of documented Redis core commands by 1.0, with exceptions listed publicly | O | A generated table: command, status, test |
| COM-3 | Random commands give the same replies as Valkey | O | [Differential tests](11-testing.md) |
| COM-4 | redis-py, ioredis, go-redis, Jedis and BullMQ work unmodified | O | Their own test suites |
| COM-5 | Algorithms visible in replies match Valkey exactly: [list](../idea/05-algorithms.md#fixed-by-compatibility) | P | Differential tests; values copied both ways |
| COM-6 | An unsupported command or option returns a clear error. It is never accepted and ignored | P | One test per listed exception |
| COM-7 | Error prefixes match (`WRONGTYPE`, `OOM`, `MOVED`, `NOSCRIPT`), because clients branch on them | P | Differential tests compare prefixes |
| COM-8 | Agents never read the source of Redis 7.4 or later, or Dragonfly. Allowed inputs are public docs, BSD code and black-box tests | O | [Clean-room rule](../../.claude/rules/clean-room.md); provenance line in pull requests |
| COM-9 | COM-8 also covers RediSearch, RedisJSON, RedisBloom and RedisTimeSeries | P | Same |
| COM-10 | Code ported from BSD projects keeps its copyright notice in a `NOTICE` file | P | Review |

## What "core command" means

Assumed, pending [Q13](../idea/08-open-questions.md#gaps-and-conflicts-in-the-founding-spec): the documented commands of one pinned Valkey version, without modules. Valkey 9.2.2 describes 451 commands and subcommands:

```bash
gh api "repos/valkey-io/valkey/contents/src/commands?ref=9.2.2" --jq '.[].name' | grep -c json
```

## Differences that are allowed

| Area | Why |
|---|---|
| Order of `KEYS`, `SCAN`, `SMEMBERS`, `HGETALL` | Unordered by contract. Tests compare as sets |
| Which key is evicted | Redis approximates too |
| `INFO` fields about internals | Same names where the meaning is the same |
| `OBJECT ENCODING` | Report the closest Redis name |
| `DEBUG` | Only what test suites need |
| Settings that tune Redis internals | Accepted by `CONFIG SET` only if they do something: COM-6 |

## Hard cases

| Case | Requirement |
|---|---|
| Lua touching undeclared keys | Works. Slower is acceptable, wrong is not. BullMQ needs it |
| Blocking commands (`BLPOP`, `XREADGROUP BLOCK`, `WAIT`) | Served in arrival order, across shards, with the exact timeout |
| Keyspace notifications | Same events, same order per key |
| Client-side caching (RESP3 tracking) | No invalidation is ever missed |
| Inline commands | Plain `telnet` text works |
| Very large pipelines | Memory stays bounded: RUN-6 |
| `MULTI` with an error inside | Same split as Redis: queue-time errors abort, run-time errors do not |
