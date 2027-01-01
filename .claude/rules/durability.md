---
paths: ["**/log/**/*.rs", "**/snapshot/**/*.rs", "**/tier/**/*.rs", "**/cluster/**/*.rs", "docs/spec/07-durability.md", "docs/spec/08-cluster.md"]
---
# Durability rules

A human reviews every change here. Specs: `docs/spec/07-durability.md`, `docs/spec/08-cluster.md`.

- Write down what the change could lose, for each mode, before writing code.
- Acknowledge after the flush completes, never after the write (`durable`).
- A flush error is fatal for that log. Never retry and continue (DUR-6).
- Checksum everything read from disk or network before using any field of it, lengths included.
- Never truncate damage that is not at the tail (DUR-7).
- Format change: new version number, reader for the old one, stored sample file in the tests.
- New file: flush the file, then its directory.
- Crash tests at every step, including during recovery.
