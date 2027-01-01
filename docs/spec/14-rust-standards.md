# 🦀 Rust standards

**Write the fast version first when it is as clear as the slow one. Ask a profile before writing one that is less clear.** Why Rust alone, without C: [language](../idea/03-language.md).

## Rules

| ID | Rule | Src | Proof |
|---|---|---|---|
| RST-1 | `unsafe` only in the memory, I/O, SIMD and FFI crates. Every other crate has `#![forbid(unsafe_code)]` | O | Compiler |
| RST-2 | Stable toolchain only. SIMD goes through `std::arch` with runtime CPU detection | O | Pinned toolchain file |
| RST-3 | A public C ABI, so every other language can bind to it | O | A C program in CI |
| RST-4 | Every `unsafe` block has a `SAFETY:` comment naming the facts it relies on. Human review required | P, review is O | Clippy `undocumented_unsafe_blocks` |
| RST-5 | Library crates do not panic on any input. `unwrap`, `expect` and unchecked indexing are banned outside tests | P | Clippy lints, fuzzing |
| RST-6 | A broken internal invariant stops the process. Recovering from the log is safer than serving wrong data | P | Simulator |
| RST-7 | Panics never cross the C ABI. The embedded library returns an error and marks the instance failed | P | Binding tests |
| RST-8 | Integer overflow is checked in release builds, except in marked kernels | P | Build profile |
| RST-9 | A new dependency needs the owner's yes, a permissive licence, and a reason not to write it | P | `cargo deny` |
| RST-10 | SIMD has a scalar twin with the same results | P | TST-8 |

## Fast by default

Clear and fast. Use these without asking.

| Write | Instead of | Why |
|---|---|---|
| `&[u8]`, borrowed from the read buffer | `String`, `Vec<u8>` copies | Keys are bytes, and copying is the cost |
| `Vec::with_capacity`, or reuse the buffer with `clear()` | Growing from empty in a loop | No reallocation |
| The loop turn's arena: `Vec::new_in(&arena)` | The global allocator | Freed in one step |
| `u32` handles | `Box`, `Rc`, `Arc` | Half the size, relocatable, no counter traffic |
| `Cell` and plain values | `Mutex`, atomics | One thread owns the shard |
| Generics or an enum | `Box<dyn Trait>` per command | Inlining. `dyn` is fine for setup code |
| `as_chunks::<16>()`, or `let s = &s[..n]` once | Indexing inside the loop | One check instead of n, and the loop vectorizes |
| Iterators over slices | Index loops | No bounds checks |
| A `#[cold]` function for errors | Building the error inline | The fast path stays small |
| `match` on a small integer | String compares | One jump |
| `size_of` asserts on hot structs | Hoping | Growth is caught in review |
| Largest fields first with `repr(C)`, or the default `repr(Rust)` | Padding holes | Smaller entries |
| Batch functions: `get_many(&[Key])` | One at a time | Overlapping cache misses |

## Ask the profile first

`get_unchecked` · manual prefetch · `select_unpredictable` · `asm!` · `#[inline(always)]` outside the SIMD crate · custom layouts through unions · new SIMD kernels.

Each needs a before/after table: [HOT-1](13-profiling.md#rules).

## Never on the hot path

`format!` · `to_string` · `clone` of data · `HashMap` with the default hasher · `async` tasks that allocate per command · logging · reading the clock · `Arc` counters shared between cores.

## Build

```toml
[profile.release]
opt-level = 3
lto = "fat"
codegen-units = 1
panic = "abort"            # embedded builds use "unwind": RST-7
overflow-checks = true     # RST-8
debug = "line-tables-only"
```

- Baseline x86-64-v2 and Armv8.0. Faster paths are [chosen at startup](../idea/09-cpu-and-simd.md#dispatch-once-not-per-call).
- PGO with [cargo-pgo](https://github.com/Kobzol/cargo-pgo), trained on the benchmark workloads, from 0.2. BOLT after that, measured separately.
- Dev profiles, fast builds and more compiler tricks: [build and dev loop](17-build-and-dev-loop.md).

## Shape

- Files under 500 lines, one job each. Errors are enums that say what to do next.
- State machines take an event and return effects. The env performs them. That is what makes simulation possible.
- No iteration over hash maps where order can be seen.
- Comments explain why. Rules are cited by ID: `// DUR-6: a failed flush is fatal`.
