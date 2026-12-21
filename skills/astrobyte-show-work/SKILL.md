---
name: astrobyte-show-work
description: Keep a short decision trail of what changed, why, and the evidence. Use for experiments, migrations, evals, unattended runs, or multi-phase work.
metadata:
  opencode/autoinvoke: "false"
---

# Astrobyte show work

Create `.astrobyte/decisions.tsv` for experiment, hill-climb, migration, and unattended-run trails unless the project defines another location. For consequential architectural decisions, write a collaborative Markdown ADR under `docs/adr/` (using `domain-modeling`) instead of appending to `decisions.tsv`. Use one row per decision:

```text
timestamp\tphase\thypothesis_or_choice\tevidence\taction\tresult\tstatus\tartifact
```

Rules:

- Record decisions, not routine commands.
- Link to configs, commits, runs, traces, metrics, tests, or screenshots instead of pasting bulk output.
- Use `accepted`, `rejected`, `inconclusive`, or `blocked` as status.
- Record failed and rejected work when it prevents repetition.
- Write history, not the present: date claims and cite `repo@commit` for code facts rather than bare "currently" or "now". Treat the log as strictly append-only: never edit or delete an existing row (even a mistaken one); add a new dated row marking the earlier claim `superseded`.
- On multi-run or resumed stretches, append a `start` row delimiting the new run or replacement agent so later audits can scope cleanly to each stretch.
- After repeated friction (workarounds, retries, or missing visibility), record one concrete environment fix to offer the operator (a deterministic check, a narrower interface, or read-only log/data access).
- Keep secrets, tokens, personal data, and raw sensitive inputs out of the log.
- Commit the trail only when it is part of the review or reproducibility contract.

Before ending, ensure the final row identifies the current state and next safe action. The trail is complete when another agent can explain the decision sequence without reading the full transcript.
