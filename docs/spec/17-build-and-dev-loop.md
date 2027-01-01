# ⚡ Build, compiler and dev loop

**An agent checks its work dozens of times per task, so the loop must take seconds. A release is built once, so it may take minutes.** Nothing here exists yet: it lands with the first code.

For people who *work on* Argali. People who *use* it: [developer experience](09-developer-experience.md).

## Rules

| ID | Rule | Src | Proof |
|---|---|---|---|
| BLD-1 | Shipped code builds on a pinned stable toolchain. A pinned nightly is for tools only: Miri, sanitizers, fuzzing | P | Release job has no nightly installed |
| BLD-2 | One command sets up a clone, one runs the full gate, and CI runs that same gate | P | CI calls the script, not its own steps |
| BLD-3 | Checks come in tiers, each with a time budget. Going over budget is a bug | P | Gate prints its timings |
| BLD-4 | No warnings on `main` | P | `build.warnings`, stable since 1.97 |
| BLD-5 | Few dependencies. A new version waits before it is used, except for security fixes | P | `cargo deny`; Cargo's minimum publish age, stable since 1.100 |
| BLD-6 | Builds are reproducible: same commit, same bytes | P | Build twice, compare |
| BLD-7 | Unused code, dependencies and features are removed, not kept for later | P | [cargo-machete](https://github.com/bnjbvr/cargo-machete), compiler lints |
| BLD-8 | Compile time and binary size are tracked on every merge | P | Trend, with an alert at 10% |

## Check tiers

| Tier | Runs | Budget | When |
|---|---|---|---|
| 1 | `cargo check` and Clippy on the touched crate | 3 s | After each edit |
| 2 | Its tests, plus 100 simulator seeds | 30 s | After each step |
| 3 | Full gate: all crates, differential run, 10,000 seeds, Miri on changed `unsafe`, count-based performance | 10 min | Once, before the pull request |
| 4 | Long simulation, fuzzing, full benchmarks, Arm64 | Hours | Nightly |

Planned commands: `bin/setup`, `bin/check [crate]`, `bin/gate`, `bin/sim --seed N`, `bin/bench <workload>`.

## Compile faster

| Trick | Why | Catch |
|---|---|---|
| Small crates in a wide graph | Crates compile in parallel, and an edit rebuilds only what depends on it | A crate everyone imports must change rarely |
| Traits and types in leaf crates, code elsewhere | Editing code does not rebuild its users | |
| Thin generic function around a plain one | The body compiles once, not once per type | Never on the hot path |
| `dyn` in setup, CLI and admin code | Same | |
| One integration test binary per crate | [Each one links separately](https://matklad.github.io/2021/09/04/fast-rust-builds.html) | |
| Few procedural macros | They run on every build and block parallelism | Write the parser by hand where it is short |
| `debug = "line-tables-only"` | Less to generate and link. Backtraces still work | No variable inspection: switch it on when debugging |
| Dependencies at `opt-level = 1` or higher in dev | The simulator runs usefully fast in dev builds | First build is slower |
| A fast linker | Linking dominates small rebuilds. `lld` is the default on x86-64 Linux since 1.90; try [mold](https://github.com/rui314/mold) and [wild](https://github.com/davidlattimore/wild) | Release builds stay on the default |
| [nextest](https://nexte.st/) | Runs tests in parallel, each in its own process | Serialize with test groups, not in-process locks |
| [sccache](https://github.com/mozilla/sccache) in CI and across worktrees | Shares compiled crates | It cannot cache incremental builds: turn those off in CI |
| One target folder per worktree | Cargo locks the folder, so parallel agents would queue | Disk space: clean up with the worktree |
| `cargo build --timings` monthly | Shows the crate everything waits for | |
| [cargo-llvm-lines](https://github.com/dtolnay/cargo-llvm-lines) | Finds generics compiled hundreds of times | |

Not yet: the Cranelift backend and the parallel front end are still [nightly-only](https://doc.rust-lang.org/cargo/guide/build-performance.html). Check each Rust release.

```toml
[profile.dev]
debug = "line-tables-only"

[profile.dev.package."*"]
opt-level = 1
debug = false

[profile.sim]              # fast, and still checks everything
inherits = "release"
lto = "off"
codegen-units = 16
debug-assertions = true
overflow-checks = true
```

## Make the binary faster

Free or nearly free. Profile-driven ones come last.

| Trick | Effect | Check |
|---|---|---|
| Fat LTO, one codegen unit | Inlines across crates | Whole-server benchmark |
| `panic = "abort"` in the server | No unwinding code | Binary size |
| `#[cold]` and `#[optimize(size)]` (1.101) on errors, setup, admin | Hot code stays dense in the instruction cache | Front-end stalls |
| Size-optimized crates for CLI and UI: `opt-level = "s"` per package | Helps the 15 MB target | Binary size |
| One `assert!(buf.len() >= n)` before a loop | Removes the checks inside it | [cargo-show-asm](https://github.com/pacak/cargo-show-asm) |
| Copy fields into locals, write back once | Values stay in registers | Loads and stores in the assembly |
| `&mut` parameters instead of `Cell` inside a kernel | The compiler knows nothing else changes them | Same |
| `NonZeroU32` handles | `Option<Handle>` stays four bytes | `size_of` assert |
| `#[repr(u8)]` enums with exhaustive `match` | A dense jump table | Assembly |
| Tables and the command hash built in `const fn` | No startup work: helps the 10 ms start | Start time |
| `const { assert!(…) }` on layouts and sizes | Mistakes fail the build | |
| Whole shard loop compiled per CPU level | SIMD inlines, one dispatch per process: [how](../idea/09-cpu-and-simd.md#dispatch-once-not-per-call) | Binary size |
| PGO on the benchmark workloads | Better layout and inlining | Train and test on different workloads |
| [BOLT](https://github.com/llvm/llvm-project/blob/main/bolt/README.md) after PGO | Packs hot code together | Keep relocations; publish its gain separately |
| Keep frame pointers | Profiles from production are readable | Measure the cost once |

**Do not:** ship `-C target-cpu=native`, tune compiler flags before the data layout is right, or keep a flag nobody re-measured after a toolchain update.

## Hygiene

| Area | Rule | Tool |
|---|---|---|
| Format | One style, never discussed | `rustfmt` |
| Lints | Set once for the workspace in `[workspace.lints]`. An `allow` needs a reason | Clippy |
| Dependencies | Licences, duplicates, advisories, sources | [cargo-deny](https://github.com/EmbarkStudios/cargo-deny) |
| Supply chain | Lockfile committed. Releases built only in CI, signed | Same |
| Public interface | No accidental break | [cargo-semver-checks](https://github.com/obi1kenobi/cargo-semver-checks) |
| Tests that test nothing | Mutate the changed code: a surviving mutant is a missing test | [cargo-mutants](https://github.com/sourcefrog/cargo-mutants) |
| Spelling | In code and docs | [typos](https://github.com/crate-ci/typos) |
| Docs | Links, anchors, indexes, unique rule IDs | Docs check |
| Comments | Say why. No commented-out code. A `TODO` carries an issue number | Lint |
| Pull requests | One concern, small, title says the effect. Delete the branch after | Review |
| Commits | Signed off (DCO), message explains why | DCO check |
| Changelog | Written for users, in the same pull request | Gate |
