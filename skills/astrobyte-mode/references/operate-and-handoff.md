# Operate and handoff playbooks

## Review

1. State the intended outcome and fixed comparison point.
2. Review spec fit, repository standards, correctness, security, data integrity, maintainability, and verification evidence.
3. For every agent-created pull request in `durable` or `production` mode, run `astrobyte-review` with the configured reviewer. Add another reviewer for a high-risk or broad change, or when the operator asks.
4. Reproduce or run code for findings that can be proven cheaply.
5. Classify findings as act, consider, note, or dismiss.

Complete when actionable findings are prioritized and unsupported concerns are filtered out.

## Long or unattended run

1. Set the target, budget, stop conditions, check-in cadence, and authority boundary. Confirm schedule cadence, event scope (for example releases-only vs commits), and soft time windows vs hard cutoffs before creating monitors or recurring schedules.
2. Create resumable state and an `astrobyte-show-work` decision trail.
3. Use idempotent steps, isolated outputs, and stateless monitors: never bind a scheduled monitor to an ephemeral PTY or session ID; probe live PID, state files, checkpoint mtimes, or log files instead. Distinguish monitor-probe failure from target-process failure so a missing session handle never falsely pauses a healthy worker.
4. Syntax-check and dry-run unattended runner scripts (avoiding fragile inline quote-escaped log parsers) and emit an alert on unexpected early exit. On macOS, tie sleep prevention to the target PID (`caffeinate -i -m -s -w <PID>`).
5. Prefer stall or no-progress detection (repeated compactions with zero edits, repeated identical file reads, or zero-edit premature exits) over arbitrary wall-clock timeouts that kill actively progressing runs. After crashes or server restarts, sweep orphan child processes and inspect saved work state before discarding progress. Honor battery, memory, and quiet-hours constraints for local GPU workloads.
6. Checkpoint verified wins. Stop on repeated unexplained failure, exhausted budget, or a decision requiring new authority.
7. Keep routine progress in artifacts or process logs, and keep scheduled-task prompts updated as milestones finish. After acknowledging the start, interrupt the operator only for a requested check-in cadence, a decision, a blocker, a safety issue, or a configured budget threshold. Send one verified completion report by default.
8. Leave the workspace and next action explicit.

Complete at the target or a declared stop condition, with enough state for another agent to resume safely and without requiring the operator to watch the run.

## Pause or resume

On pause, record current branch, worktree state, running processes, artifacts, last evidence, unresolved decision, and exact next command. On resume, verify those facts against live state before acting.

## Shipping

1. Verify the exact revision and artifact intended for release.
2. Run required quality, security, migration, and rollback checks.
3. Confirm monitoring and ownership for the observation window.
4. Perform external release actions only within explicit authority.

Complete when the shipped artifact is identified, verified, observable, and recoverable.

## Handoff

Capture outcome, current state, decisions with rationale, changed artifacts, verification, known risks, and the next safe action. Keep raw logs behind file pointers.
