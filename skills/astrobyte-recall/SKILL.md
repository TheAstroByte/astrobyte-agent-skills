---
name: astrobyte-recall
description: Rebuild where work was left from repo evidence, handoffs, decision trails, and history. Use when resuming work, switching harnesses, or changing machines.
metadata:
  opencode/autoinvoke: "false"
---

# Astrobyte recall

1. Read repository instructions and current Git state.
2. Inspect recent commits, active branches or worktrees, open changes, project handoffs, `.astrobyte/decisions.tsv`, run state, and generated next-step prompts.
3. Use harness session or thread history when available, including related prior threads when investigating regressions. Treat transcripts as evidence that may be stale. On terse operator follow-ups such as `"Try again"`, inspect the most recent failed scheduled task or run in the thread before acting on the main app.
4. Verify claimed running processes, files, artifacts, tests, metrics, and remote state before relying on them.
5. Separate facts, likely inferences, and unresolved questions.

Return (for a quick read-only status summary, you may compress this to four fields: *What this is*, *Where it's at*, *What's left*, and *Next step* with recommendation first):

- objective
- completed and verified work
- current live state
- decisions and rationale
- uncommitted or external state
- blockers and risks
- exact next safe action
- evidence locations

Recall is complete when another agent can continue without repeating completed work or trusting stale transcript claims.
