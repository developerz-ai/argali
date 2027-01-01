---
paths: ["**/mem/**/*.rs", "**/simd/**/*.rs", "**/env-real/**/*.rs", "**/capi/**/*.rs", "**/script/**/*.rs"]
---
# Unsafe rules

A human reviews every change in these crates. Say so in the pull request.

- Smallest possible block. Safe interface around it. No `unsafe` leaks to callers.
- `// SAFETY:` names each fact relied on: bounds, alignment, initialization, aliasing, lifetime.
- Run Miri where it can run. Where it cannot (system calls, FFI), run AddressSanitizer and say so.
- Buffers given to the kernel belong to the operation until its completion arrives, even after cancel (RUN-8).
- SIMD: scalar twin with equal results, tested at every length and alignment. Never read past the end of a buffer.
- Runtime CPU detection before any `#[target_feature]` call.
- Panics never cross the C ABI (RST-7).
- Atomics: name the pair each ordering forms. Add a loom test. Run on Arm64.
