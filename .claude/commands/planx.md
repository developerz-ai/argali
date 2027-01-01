---
description: Plan a change into small, self-contained slices. No code.
argument-hint: <goal or release step>
---
Plan: $ARGUMENTS

1. Use the `architect` agent. It reads the owning spec and the open questions first.
2. A blocking open question: stop and report it with the assumption on file.
3. Write `docs/plans/<YYYY>/<MM>/<DD>/<1NN>-<slug>/`, numbered from 101 each day: `overview.md` (goal, rule IDs, slices in order, done when, risks) and one file per slice.
4. Each slice names its files, its failing test, and a `verify:` for each step. Link to docs, do not paste them.
5. Show the path and the slice list. Stop.
