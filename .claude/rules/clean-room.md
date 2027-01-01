# Clean room

Loads every session. Breaking this can force code to be thrown away.

**Never open, fetch, search inside, or paste source code from:**
- Redis 7.4 or later
- RediSearch, RedisJSON, RedisBloom, RedisTimeSeries
- Dragonfly, any version, including the docs folder in its source repository

This covers GitHub, mirrors, package sources, code search results, and code quoted in blogs or answers. If such code appears in a result, stop reading it, do not use it, and say so.

**Allowed:** public documentation and blogs of any project · black-box tests against any server · source of Valkey, Redis 7.2 and older, KeyDB, Memcached (BSD), Garnet (MIT), Kvrocks (Apache-2.0).

- Read docs for behaviour, then write our own words. Redis and Valkey docs have share-alike licences.
- Code ported from a BSD, MIT or Apache project keeps its notice in `NOTICE`. Say so in the pull request.
- GPL tools may be run, never copied or linked.
- Pull requests that add behaviour say where it was learned: `Provenance: Valkey 9.2.2 src/geohash.c (BSD-3-Clause)`.

Spec: COM-8 to COM-10. Who is readable: `docs/idea/02-prior-art.md`.
