---
description: Implement one planned slice, from failing test to reviewed change.
argument-hint: <path to slice>
---
Implement: $ARGUMENTS

1. Read the slice and the rules it names. Stage is docs only until the owner asks for code: if no code exists yet, stop and ask.
2. `rust-engineer` implements it, failing test first. Commands and replies: `compat-engineer`.
3. Engine, log, transactions or cluster touched: `sim-hunter`.
4. Hot path touched: `perf-engineer` posts before and after.
5. `reviewer` on the diff. Fix, then review again.
6. `docs-keeper` updates the spec and indexes.
7. Report the tests, numbers and findings, and whether a human must review.
