---
paths: ["docs/**", "README.md", "CLAUDE.md", ".claude/**"]
---
# Docs rules

- Lead with the rule. Plain words, short sentences. Tables for three or more rows. Emoji in the H1 only.
- One topic per file, one owning doc per fact. Link, do not copy. Under 400 lines.
- A new doc gets a row in its folder's `README.md`.
- Use the vocabulary in `docs/idea/01-vision.md`.
- No invented numbers. Cite a source, measure it, or call it a target or hypothesis.
- Date what can go stale (`As of 2027-01`), or give the command that refreshes it.
- **Spec rules:** ID, one testable statement, `Src`, proof. IDs are permanent: never renumber or reuse.
- New rules are `P`. Only the owner turns `P` into `O`, or changes an `O`.
- Undecided: add to `docs/idea/08-open-questions.md` with an assumption. Never settle it silently.
- Code that does not exist yet is described as planned.
- No secrets, private hosts or client names.
