---
name: astrobyte-show-work
description: Keep a short decision trail of what changed, why, and the evidence. Use for experiments, migrations, evals, unattended runs, or multi-phase work.
metadata:
  opencode/autoinvoke: "false"
---

# Astrobyte show work

Create `.astrobyte/decisions.tsv` unless the project defines another location. Use one row per decision:

```text
timestamp\tphase\thypothesis_or_choice\tevidence\taction\tresult\tstatus\tartifact
```

Rules:

- Record decisions, not routine commands.
- Link to configs, commits, runs, traces, metrics, tests, or screenshots instead of pasting bulk output.
- Use `accepted`, `rejected`, `inconclusive`, or `blocked` as status.
- Record failed and rejected work when it prevents repetition.
- Write history, not the present: date claims and cite `repo@commit` for code facts rather than bare "currently" or "now". When a fact changes, add a new dated row and mark the earlier claim superseded instead of silently overwriting it.
- After repeated friction (workarounds, retries, or missing visibility), record one concrete environment fix to offer the operator (a deterministic check, a narrower interface, or read-only log/data access).
- Keep secrets, tokens, personal data, and raw sensitive inputs out of the log.
- Commit the trail only when it is part of the review or reproducibility contract.

Before ending, ensure the final row identifies the current state and next safe action. The trail is complete when another agent can explain the decision sequence without reading the full transcript.
