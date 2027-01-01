---
description: Find the hot spot in a workload and fix it with evidence.
argument-hint: <workload or symptom>
---
Use the `perf-engineer` agent on: $ARGUMENTS

Follow the loop in `docs/spec/13-profiling.md`. End with a before/after table (median and spread of five runs, instructions, allocations, cache misses, bytes per key) and the mechanism in one sentence. No win: say so, revert, and record what was ruled out.
