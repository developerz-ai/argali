# 🔁 Runtime and I/O

**One thread per core, each running its own loop over its own data.** No Tokio on the data path.

## One turn of a shard loop

1. Collect completions: network, disk, messages from other shards.
2. Read the clock once.
3. Parse every complete command in every ready buffer.
4. Hash and prefetch all keys.
5. Execute local commands; batch the rest into messages.
6. Run a bounded slice of background work: expiry, eviction, snapshot, freeing.
7. Submit log writes, messages and replies together.
8. Spin briefly, then sleep until something arrives.

## Rules

| ID | Rule | Src | Proof |
|---|---|---|---|
| RUN-1 | Own thread-per-core runtime. No Tokio on the data path | O | Dependency check on engine crates |
| RUN-2 | If io_uring is unavailable, fall back to epoll automatically. macOS uses kqueue | O | CI runs the suite with io_uring blocked |
| RUN-3 | `argali doctor` and the startup log say which backend runs, and why | P | Test under a restrictive seccomp profile |
| RUN-4 | A shard never blocks: no blocking system call, lock or sleep | P | Simulator stall check; watchdog in debug builds |
| RUN-5 | Work longer than its time slice yields and continues later. Commands stay atomic to clients while they yield | P | p99.9 of `GET` while a large `ZUNIONSTORE` runs |
| RUN-6 | Every queue is bounded. When full, stop reading from clients | P | Simulator with a stalled shard; memory stays flat |
| RUN-7 | Replies on one connection keep command order, whichever shard served them | P | Differential test with random pipelines |
| RUN-8 | A buffer handed to the kernel is owned by the operation until its completion arrives, even if the client is gone | P | Simulator: cancel at every step; AddressSanitizer |
| RUN-9 | Shard count follows the container's CPU quota, not the host's core count | P | Test in a 2-CPU container on a larger host |
| RUN-10 | One clock value per loop turn is used by every command in it | P | Simulator |

## Backends

| | io_uring | epoll | kqueue |
|---|---|---|---|
| Where | Linux, preferred | Linux fallback | macOS development |
| Network | Multishot accept and receive, provided buffers | Readiness, batched reads and writes | Readiness |
| Disk | Direct I/O, registered buffers | Direct I/O on a helper thread | Files on a helper thread |
| Performance targets apply | Yes | Reported separately | No |

Docker's default profile [blocks io_uring](https://docs.docker.com/engine/security/seccomp/), because it has been used to escape containers. So epoll is what many production users will run: it is a first-class backend with its own benchmarks.

The awkward part in Rust is RUN-8. Dropping a future does not stop the kernel from writing into its buffer: [background](https://without.boats/blog/io-uring/).
