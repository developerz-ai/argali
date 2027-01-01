# 🦀 Language: Rust, not a Rust and C hybrid

**Write the engine in Rust, optimized by default. Use C only as a vendored library behind one FFI crate, when it passes the entry test below. Never write our own C.**

The founding spec picks Rust. This page adds the hybrid question and answers it with what stable Rust offers as of 2027-01 (1.101.0).

## The pick

Agents write most of the code, so the language must reject bad code before review.

| Language | For | Against | Verdict |
|---|---|---|---|
| **Rust** | Memory and thread safety, no GC, easy static builds, strong test tools | io_uring buffer ownership is awkward, compiles slowly | **Pick** |
| C++23 | Mature: Seastar, Folly, and Dragonfly as proof | Agents can introduce memory bugs that pass review, painful builds | Runner-up |
| C | Small, portable, what Redis uses | No safety, and everything is written by hand | No |
| Zig | Excellent control, TigerBeetle as proof | Not yet 1.0, less training data for agents | Revisit later |
| Nim | Pleasant to write | Small ecosystem, few production databases, less training data | No |
| **Rust + our own C** | Familiar path to hand-tuned kernels | Costs below, and the gains are now available in Rust | **No** |

## Would C be faster?

For this workload, we expect no measurable win. `clang` and `rustc` share the LLVM optimizer, and the features that once forced a drop to C are now stable:

| You would reach for C to get | Stable Rust has | Since |
|---|---|---|
| SIMD intrinsics, AVX-512 included | `std::arch`, safe `#[target_feature]` functions | 1.89, 1.86 |
| SIMD helpers that inline into their caller | `#[inline(always)]` together with `#[target_feature]` | 1.101 |
| Per-shard arenas and pools in collections | `std::alloc::Allocator`, `Vec::new_in`, `Box::new_in` | 1.100 |
| `likely` and `unlikely` | `hint::cold_path`, `hint::select_unpredictable` | 1.95, 1.88 |
| Fixed-width loops that vectorize | `slice::as_chunks` | 1.88 |
| Hand-written entry points | `#[unsafe(naked)]`, `asm!` | 1.88, 1.59 |

Source: [Rust release notes](https://doc.rust-lang.org/stable/releases.html). `std::simd` does not appear in the stable notes, which is why the spec uses `std::arch`.

**Where C is still ahead:** Arm prefetch, SVE, and Intel AMX have intrinsics in C compilers but are nightly-only in Rust. `asm!` covers the ones we need: [list](09-cpu-and-simd.md#what-stable-rust-gives-us).

Two more facts:

- **Bounds checks are rarely the cost.** Readyset removed them from a production Rust database and called the difference [negligible](https://readyset.io/blog/bounds-checks). They matter when they stop a tight loop from vectorizing. The fix is `as_chunks` or one up-front length check, not another language.
- **`&mut` is a promise C lacks.** Rust tells LLVM that two mutable references never alias. C needs `restrict`, written by hand and unchecked.

## What a hybrid costs

| Cost | Why it hurts here |
|---|---|
| [Miri](https://github.com/rust-lang/miri) cannot run most foreign functions | The spec requires Miri on `unsafe` code. C is a blind spot in the riskiest place |
| The simulator cannot see inside C | Hidden clocks, allocation and threads break seed replay |
| Calls do not inline without [cross-language LTO](https://doc.rust-lang.org/rustc/linker-plugin-lto.html) | It needs `clang` and `rustc` on matching LLVM versions, for four targets |
| Memory safety ends at the boundary | Google reports about [1000 times fewer](https://security.googleblog.com/2025/11/rust-in-android-move-fast-fix-things.html) memory-safety vulnerabilities per line in Android's Rust than in its C and C++ |
| Two sets of rules, linters and reviewers | Agents follow one well, two badly |

The warning is close to home: [CVE-2025-49844](https://nvd.nist.gov/vuln/detail/CVE-2025-49844) is a use-after-free reachable from a Lua script in Redis, and it sits in C code.

## When C is allowed

All of these, or the answer is no:

1. It is a mature third-party library, not our code.
2. Its licence is permissive and its upstream is fuzzed and maintained.
3. It is not called per command on the hot path.
4. It takes its memory, time and randomness from us.
5. A Rust alternative was measured and lost, with the numbers in the pull request.
6. The owner said yes.

| Candidate | Likely answer | Reason |
|---|---|---|
| Lua 5.1 | C behind FFI, sandboxed | Scripts depend on exact Lua 5.1 behaviour. Largest C risk, so it gets its own fuzzing. Undecided: [Q9](08-open-questions.md) |
| io_uring | Rust, direct system calls | The interface is shared memory and three calls. `liburing` adds little |
| TLS | [rustls](https://github.com/rustls/rustls) | Its crypto provider may contain C or assembly. Accepted as a vetted dependency |
| Zstandard | Measure both | Only for cold values and snapshots, off the hot path |
| Hash, CRC, parsing, number formatting | Rust | Hot path |

## When Rust loses a benchmark

Work down this list. Stop when it is fixed.

1. Read the assembly (`cargo asm`). Look for a bounds check, a call that did not inline, or a loop that did not vectorize.
2. Reshape the data: slices, `as_chunks`, smaller types, fewer branches.
3. Use `std::arch` with a scalar fallback.
4. Use `asm!` for one function, with the scalar version kept as the test oracle.

C is not on the list: step 4 already gives full control without a second compiler.

Rules that follow from this page: [Rust standards](../spec/14-rust-standards.md).
