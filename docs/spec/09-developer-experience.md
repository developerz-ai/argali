# 🧑‍💻 Developer and CI experience

**Running `argali` with no config gives a working server on port 6379, bound to localhost.** Everything else is optional and lives in one TOML file.

## Commands

| Command | Does | Ships |
|---|---|---|
| `argali` | Starts with settings tuned to the machine or container | 0.1 |
| `argali dev` | Starts or joins one shared dev server, creates this folder's project on first use, prints its `REDIS_URL`, and stops when idle | 0.1 |
| `argali run -- npm test` | Runs a command against a throwaway database, then deletes it | 0.1 |
| `argali --mode cache --memory 4gb` | Covers most production setups | 0.1 |
| `argali ls` | Lists projects with memory, keys and last use | 0.1 |
| `argali fork main` | Copies another branch's data instantly, sharing memory until it changes | 0.3 |
| `argali reset` | Restores the project's seed data | 0.3 |
| `argali join <host>` | Joins a cluster | 0.4 |
| `argali import redis://host` | Copies live data from Redis or Valkey | Not set |
| `argali doctor` | Finds problems and prints the fix | Not set |

## Many projects, one server

| ID | Rule | Src | Proof |
|---|---|---|---|
| DEV-1 | All projects share port 6379. The login in the URL picks the project: `redis://shop:dev@localhost:6379` | O | Unmodified clients, two projects |
| DEV-2 | Tools that cannot send a login get a fixed port or Unix socket per project | O | Test with a plain client |
| DEV-3 | Each project has its own databases 0 to 15, `FLUSHALL`, pub/sub, settings, memory cap and clock | O | `FLUSHALL` in one, check the others |
| DEV-4 | Every git worktree gets its own data | O | Two worktrees of one repository |
| DEV-5 | Unused projects sleep to disk and wake on the next connection (0.3) | O | Idle memory with 100 sleeping projects |
| DEV-6 | One project's runaway loop cannot starve the others | O | p99 of project B while A loops |
| DEV-7 | A committed `argali.toml` holds mode, limits and seed data, so a new teammate runs one command | O | Fresh clone test |
| DEV-8 | Containers reach the same server through an opt-in listener on the Docker network | O | Compose test |
| DEV-9 | `argali run` deletes its database even if the command crashes or is killed | P | Kill it at random |
| DEV-10 | Two `argali dev` started at once end with one server | P | Start 20 together |
| DEV-11 | Commands that print for people also take `--json` | P | Snapshot tests |

## Built for tests

| Feature | Use | Ships |
|---|---|---|
| Namespace per test | Parallel tests never collide on `FLUSHALL` | 0.1 |
| Snapshot and reset | Load fixtures once, restore before each test | 0.1 in memory: [Q8](../idea/08-open-questions.md#gaps-and-conflicts-in-the-founding-spec) |
| Fake clock | Jump ahead an hour to test a TTL without sleeping | 0.1 |
| Fault injection | Latency, dropped connections, failover, eviction | 0.1, failover with 0.4 |
| Strict mode | Fails on `KEYS *`, missing TTLs and cross-slot commands | 0.1 |
| Record and replay | Capture a failing run and repeat it locally | 0.1 |

| ID | Rule | Src | Proof |
|---|---|---|---|
| DEV-20 | Fake clock and fault injection are disabled unless the server starts with `argali dev` or `--test` | O | Commands refused in a normal server |
| DEV-21 | Moving the fake clock fires everything due, in order, before the command returns | P | TTL, queue and schedule tests |
| DEV-22 | A new namespace is usable in under 1 ms | P | Benchmark |

## Ships as

| Channel | Order |
|---|---|
| Static binaries for Linux and macOS, x64 and ARM | First |
| Docker image, GitHub Action, Testcontainers module | First |
| Embedded bindings for Node/Bun and Python | First |
| Embedded bindings for Go and Java | Then |
| Windows | Through WSL or Docker |
