# 🛠️ Operations

## Two dashboards

There are two because Ultimate needs Bun and Postgres, and the Argali binary must need nothing.

| | Built-in UI | Argali Console |
|---|---|---|
| Built with | Static SolidJS, inside the binary | [Ultimate](https://github.com/developerz-ai/ultimate): Bun, Postgres, SolidJS |
| For | One developer, one node or cluster | Teams running several clusters |
| Includes | Key browser, live commands, slow log, memory map, queues, project switcher | Users and roles, audit log, alerts, history, resharding, backups |
| Ships | 0.2 | 0.4 |

Both share one SolidJS component library and one HTTP admin API.

| ID | Rule | Src | Proof |
|---|---|---|---|
| OPS-1 | The binary needs nothing else to run | O | Start in an empty container |
| OPS-2 | Both dashboards use the same HTTP admin API | O | No private endpoint exists |
| OPS-3 | An open dashboard never slows the server: live views are sampled and bounded | P | p99.9 with ten open dashboards |

## Security

| ID | Rule | Src | Proof |
|---|---|---|---|
| OPS-10 | Redis-compatible ACLs, TLS and mutual TLS | O | Differential ACL tests; TLS client suites |
| OPS-11 | Listening beyond localhost requires a password or an explicit override | O | The server refuses to start |
| OPS-12 | The MCP server for AI agents is off by default, and read-only when enabled | O | Write attempts fail |
| OPS-13 | Nothing before login allocates more than a small fixed amount | P | Fuzzing unauthenticated connections |
| OPS-14 | Secrets never appear in logs, errors, `INFO`, crash reports or the slow log | P | Search output for planted secrets |
| OPS-15 | The admin API needs a login, and checks the origin of browser requests | P | Cross-site request test against localhost |
| OPS-16 | Values shown to an AI agent are marked as data, not instructions | P | MCP response test |
| OPS-17 | Releases are signed, built only in CI, and list their dependencies | P | Verification command in the docs |

OPS-15 matters in development too: any website can send requests to `localhost`.

## Observability

| ID | Rule | Src | Proof |
|---|---|---|---|
| OPS-20 | Prometheus metrics and OpenTelemetry traces | O | Scrape test; trace test |
| OPS-21 | Hot keys, big keys and load per core are tracked continuously at low cost | O | Throughput with and without: under 1% apart |
| OPS-22 | Every latency metric is a histogram, never an average | P | Metric review |
| OPS-23 | A short CPU profile can be taken from a running server | P | [HOT-6](13-profiling.md#rules) |
| OPS-24 | Errors say what happened, why, and the command that fixes it | P | Snapshot tests of messages |
| OPS-25 | Metrics name the shard, so one overloaded core is visible behind a healthy average | P | Dashboard test with one hot key |
