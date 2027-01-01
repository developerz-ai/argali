---
paths: ["**/engine/**/*.rs", "**/types/**/*.rs", "**/prim/**/*.rs", "**/cluster/**/*.rs", "**/sim/**/*.rs"]
---
# Determinism rules

Same seed, same bytes. One leak makes every simulator failure impossible to replay.

- No `Instant::now`, `SystemTime`, `thread_rng`, `std::fs`, `std::net`, `std::thread`. Use the env traits.
- No iteration over hash maps where order reaches a reply, the log, a hash or a message.
- No addresses, thread IDs or capacity values in logic.
- State machines: event in, effects out. The env performs effects.
- Log and replicate effects, never commands (DUR-9).
- Floats: store the result of `INCRBYFLOAT`, never replay the addition.
- Random behaviour (`SPOP`, `RANDOMKEY`, sampling) draws from the env's seeded stream.
