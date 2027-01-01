# 📐 Spec

What Argali must do. Binding. Why it is so: [idea](../idea/README.md).

| Doc | Prefix | Owns |
|---|---|---|
| [01-architecture.md](01-architecture.md) | `ARC` | Layers, crates, the rules that are expensive to change |
| [02-runtime-io.md](02-runtime-io.md) | `RUN` | Shard loop, messages, io_uring, epoll, kqueue |
| [03-memory-primitives.md](03-memory-primitives.md) | `MEM` | Allocator, memory limits, guarantees of the six primitives |
| [04-data-types.md](04-data-types.md) | `TYP` | Every type and when it ships; native types |
| [05-protocols-compat.md](05-protocols-compat.md) | `COM` | RESP, Memcached, what compatible means, clean room |
| [06-transactions.md](06-transactions.md) | `TXN` | MULTI, Lua, multi-key commands |
| [07-durability.md](07-durability.md) | `DUR` | Modes, log, snapshots, tiering, recovery |
| [08-cluster.md](08-cluster.md) | `CLU` | Slots, Raft metadata, replication, failover, resharding |
| [09-developer-experience.md](09-developer-experience.md) | `DEV` | CLI, projects, test features, packaging |
| [10-operations.md](10-operations.md) | `OPS` | Dashboards, security, metrics |
| [11-testing.md](11-testing.md) | `TST` | Simulator, differential, fuzz, Jepsen-style |
| [12-performance.md](12-performance.md) | `PRF` | Targets, benchmark method, regression gate |
| [13-profiling.md](13-profiling.md) | `HOT` | Finding and fixing hot spots |
| [14-rust-standards.md](14-rust-standards.md) | `RST` | How Rust is written here: fast by default |
| [15-releases.md](15-releases.md) | `REL` | Releases, gates, versioning, licence |
| [16-maintenance.md](16-maintenance.md) | `MNT` | Long-term upkeep by dz, keeping up with other projects |
| [17-build-and-dev-loop.md](17-build-and-dev-loop.md) | `BLD` | Fast builds, compiler tricks, check tiers, hygiene |

## How to read a rule

| Column | Meaning |
|---|---|
| ID | Permanent. Never renumbered or reused. Cite it in code, tests and reviews |
| Rule | One testable statement |
| Src | `O`: the owner's founding spec, 2027-01-01. `P`: proposed here, not binding until the owner accepts it |
| Proof | What fails when the rule is broken. A rule with no proof is a wish |

To change a rule: edit it in the same pull request as the code and tests. Changes to an `O` rule need the owner.
