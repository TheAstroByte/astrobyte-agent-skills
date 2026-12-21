---
name: astrobyte-formal-verify
description: Create or maintain a project-local formal verification skill for races, retries, state machines, parsers, or invariants. Use when tests alone miss high-cost bugs.
disable-model-invocation: true
metadata:
  opencode/autoinvoke: "false"
---

# Astrobyte formal verification

A test checks the cases someone thought to write. Formal verification checks every case in a stated scope: every interleaving in a model, every input up to a bound, or every input. Use this skill either to **create** a project-local formal verification skill (`.agents/skills/formal-verify-<area>/SKILL.md`) or to **maintain** an existing one after covered code changes.

## Create a formal verification skill

### 1. Choose the target from the code

Inspect the repository first and ask the user only what cannot be observed. A good target is a promise the code makes where a break harms users and tests rarely reach the failure case (concurrency, retries, state machines, parsers, migrations, or unsafe boundaries). Choose the strongest target, not the easiest one.

### 2. Let the question choose the tool

Pick the lowest-cost tool that answers the question and that the repo's developers can install and run:

- Bad event orderings or races: model checker over a small model of the design (TLA+ / TLC is the default in any language).
- Input-exhaustive code invariants (memory safety, overflow, data-structure invariants): code-level SMT verifier, model checker, or property-based generator on real code when no verifier exists for the language.
- Unbounded invariants: proof assistant when bounds are not enough.

Explain why the tool was chosen.

### 3. Quality bar

- **True to the code:** every modeled step maps to real code a reviewer can open, with repo names and matching atomicity.
- **Able to fail:** demonstrate each property failing on a broken scratch variant (removed check or reordered step).
- **Findings stay findings:** if current code breaks the property, report the counterexample in the code's terms. Never weaken the property or model to pass, and never edit product code unless asked.
- **Honest about scope:** state bounds, assumptions, and what is excluded.
- **Readable without the tool:** state the property and harm in one plain sentence each, and show counterexamples as a short sequence of steps in the code's words (plus a compact Mermaid state chart when helpful).
- **Cheap and tracked:** one reproducible command with a pinned tool version, plus the covered files/functions and the **sync commit** where the model was last confirmed true to the code.

### 4. Generate and prove before handoff

Write the project-local skill with complete frontmatter, real paths/commands, coverage record, sync commit, and instructions to advance the sync commit only after confirming alignment. Follow the generated skill once on a scratch break in the real code, confirm it catches the break, revert the scratch edit, and confirm the baseline result before handing off.

## Maintain a formal verification skill

Edit only verification artifacts (models, harnesses, property files, and the verify skill) unless the user asks for product fixes. Classify each check as **in sync**, **updated**, **bug**, or **blocked** (a check can be both `updated` and `bug`).

1. **Find and run as-is:** locate the project formal-verify skill(s), collect property, covered code, bounds, command, and sync commit (fall back to the last commit touching the verification files if absent), and run once before editing.
2. **Read every change to covered code:** diff covered files (and moved/renamed functions or new writers of guarded state) from sync commit to current HEAD. Classify each change against the model: *no effect*, *verification drifted*, *promise changed on purpose* (cite docs/tests/commit evidence), or *promise may be broken*.
3. **Update from the code, not from the result:** align the model/harness with current code before rerunning. Change a property only for an intended promise change with cited evidence; report any bound reduction explicitly.
4. **Rerun and verify non-vacuity:**
   - **Pass:** inject a scratch break matching the guarded property, confirm the updated check catches it, then revert the scratch break.
   - **Fail:** replay the counterexample step by step against real code. Fix modeling mistakes; if every step can happen in code, report the introducing commit, plain-English trace, harm, and optional repro evidence without committing product edits.
5. **Advance sync commit:** update covered paths, commands, bounds, and sync commit (never advance for a `blocked` check), and re-run the skill once end to end. Put verification updates in their own change, separate from product fixes.
