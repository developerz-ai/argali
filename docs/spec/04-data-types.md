# 🗃️ Data types

Redis core types first, then the native types that replace fragile Lua scripts.

| Release | Types | API |
|---|---|---|
| 0.1 | Strings, hashes, lists, sets, sorted sets, TTL, pub/sub | RESP2, RESP3, embedded library |
| 0.2 | Streams, bitmaps, HyperLogLog, geo, transactions, Lua | Memcached |
| 0.3 | Queue, rate limiter, lock with fencing tokens, scheduler | `RAM.*` commands |
| 0.5 | JSON, Bloom, Cuckoo, Count-Min, Top-K, t-digest, time series | Redis module commands |
| 0.6 | Vectors, search index, semantic cache | Redis search and vector commands |
| After 1.0 | CRDT types, agent memory, windowed counters, light graph, WASM functions | To be designed |

## Rules

| ID | Rule | Src | Proof |
|---|---|---|---|
| TYP-1 | Native types are reachable from any Redis client as raw `RAM.*` commands | O | Client suites call them without a plugin |
| TYP-2 | Each namespace has one primary API. Memcached can read and write plain strings in a Redis namespace, and nothing else | O | Memcached on a hash key returns an error |
| TYP-3 | Java apps use Argali through a JCache (JSR-107) client | O | The JCache compatibility kit |
| TYP-4 | A type changes encoding without changing any reply, except `OBJECT ENCODING` | P | Differential tests around every threshold |
| TYP-5 | Deleting any value, however large, does not stall its shard | P | p99.9 while deleting 10 M elements |
| TYP-6 | Every type supports TTL, `RENAME`, `COPY`, `DUMP`, `RESTORE`, `MEMORY USAGE` and snapshots | P | One generic suite, run for each type |

## Native types

Command names and arguments are to be designed before 0.3. These guarantees come first.

### Queue

| ID | Rule | Src | Proof |
|---|---|---|---|
| TYP-10 | Delivery is at least once. A job is never lost in a mode that keeps its data | P | Simulator kills workers and servers at every step |
| TYP-11 | A job taken and not acknowledged returns after its visibility timeout | P | Fake clock |
| TYP-12 | Retries use backoff with jitter. After the limit, the job moves to a dead-letter queue | P | Fake clock |
| TYP-13 | Within one priority, jobs start in the order they became ready | P | Model test |
| TYP-14 | Waiting workers are woken, never polling | P | Commands per idle minute: zero |

### Rate limiter

| ID | Rule | Src | Proof |
|---|---|---|---|
| TYP-20 | One atomic command decides, and returns allowed, remaining and retry-after | P | Concurrency test: never above the limit |
| TYP-21 | Constant memory per key, whatever the rate | P | `MEMORY USAGE` |
| TYP-22 | Time comes from the shard, never the client | P | API has no time argument |

### Lock

| ID | Rule | Src | Proof |
|---|---|---|---|
| TYP-30 | Every grant returns a fencing token larger than all earlier tokens for that lock | O | Simulator, across restarts |
| TYP-31 | In `durable`, tokens keep growing across failover. In `cache` and `store` they may not, and the docs say so | P | Simulator with failover |
| TYP-32 | Only the current holder can extend or release | P | Model test |

### Scheduler

| ID | Rule | Src | Proof |
|---|---|---|---|
| TYP-40 | A schedule puts a job in a queue at its time: once, at an interval, or by cron with a time zone | P | Fake clock, across daylight saving changes |
| TYP-41 | After downtime, each schedule's policy decides: skip, run once, or run all missed | P | Simulator |
| TYP-42 | In a cluster, one due time produces one job | P | Simulator with failover |
