---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save to the temporary directory of the user's OS (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows) - not the current workspace.

Start with the date and time written and warn the next agent that claims in the document may be stale: check live branches, PRs, issues, and workspace state before acting. Make any waiting user decisions decidable from the handoff alone (option, recommendation, evidence, risk).

Include a "suggested skills" section naming relevant skills and available paths. The next agent uses its host's supported invocation or an authorized file read, subject to invocation controls and permissions; a literal `Skill` tool is not required. A recommendation does not itself authorize an explicit-only operation.

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.
