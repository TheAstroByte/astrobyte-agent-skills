# PR body guide

Use this guide non-destructively when writing or updating a PR description:

- **Repository template first:** if the repository has a PR template (for example `.github/PULL_REQUEST_TEMPLATE.md`), fill its sections and use the visual summary, before/after evidence, and merge-danger patterns inside them.
- **Default layout when no template exists:** use the compact template below.
- **Operator vs reviewer boundary:** keep internal workflow narration, review ledgers, council tables, and model routing out of PR prose unless the change itself is about them or the operator asks for them.
- **Domain language:** use the repository's canonical terms (from `GLOSSARY.md` when present) and skip preambles.

```markdown
## Summary

<smallest visual that explains the change: diagram, diff-sketch, call tree, or file tree>

## Evidence

- **Before:** <screenshot, command output, or failing test>
- **After:** <screenshot, command output, or passing test>

## Merge Danger

**Door:** <one-way or two-way>
**Blast Radius:** <low | medium | high> — <brief scope of impact and rollback path>
```

## Choosing the summary visual

Pick the smallest view that makes the key change obvious. Rarely use more than one or two.

- **Algorithm or control flow:** short pseudocode or a `diff` block showing the before/after logic.
- **Runtime call chain:** shallow indented call tree (or `diff` of the call tree).
- **UI structure:** component tree showing relevant state and module boundaries.
- **File layout or refactor:** shallow file tree with one-line roles (or `diff` of the tree).
- **Cross-component interaction:** Mermaid `sequenceDiagram` or `flowchart`.
- **New contract or signature:** small code block showing the target shape when omitted context would hide ownership.

## Evidence

Show concrete before/after proof that matches the change:

- **Visual changes:** before/after screenshots when the environment captures them.
- **Behavior or bug fixes:** exact command, test run, or concise before/after output. Note any verification limits honestly.

## Merge danger

- **Door:** state whether the change is a **two-way door** (cheap to revert) or a **one-way door** (migrations, destructive operations, public contract breaks, external side effects).
- **Blast radius:** name what could break for callers, users, or downstream jobs (for example data contracts, layout shifts, mobile viewports, CLI flags) and how to roll back.

Adapted from Matt Pocock's `pr` skill (`mattpocock/skills`) and Dex Horthy's `show-me` skill (`humanlayer/skills`).
