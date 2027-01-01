---
description: Add or change a spec rule properly, or check the spec for gaps and contradictions.
argument-hint: <rule, topic, or "check">
---
Spec work: $ARGUMENTS

**For a rule:** find the owning doc in `docs/spec/README.md`. Write one testable statement with the next free ID, `Src` = `P`, and a proof. Changing an `O` rule: propose the text and ask the owner.

**For "check":** report
1. rules without a proof, or a proof that could not fail;
2. duplicate IDs, dead links, missing index rows;
3. contradictions between specs, or between a feature and its release;
4. promises with no release, and releases with no gate;
5. open questions now answered by the docs.

Findings go in a table, most costly first. New conflicts are added to `docs/idea/08-open-questions.md` with an assumption.
