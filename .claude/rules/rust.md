---
paths: ["**/*.rs", "**/Cargo.toml"]
---
# Rust rules

Full list and reasons: `docs/spec/14-rust-standards.md`. Fast by default:

- Borrow `&[u8]`. Reuse buffers. Use the turn's arena: `Vec::new_in(&arena)`.
- `u32` handles, not `Box` or `Arc`. `Cell`, not `Mutex`: one thread owns a shard.
- One length check, then slices, iterators or `as_chunks`. No indexing inside hot loops.
- Generics or enums on the hot path. Errors in `#[cold]` functions.
- Never on the hot path: `format!`, `clone` of data, logging, reading the clock, default-hasher `HashMap`.
- No `unwrap` or `expect` outside tests. Errors are enums. Broken invariant: stop the process.
- `unsafe` only in the memory, I/O, SIMD and FFI crates: `.claude/rules/unsafe.md`.
- Less clear but faster needs a profile and a before/after table (HOT-1).
- No C code. No new dependency without the owner's yes.
