---
name: catch-up
description: Trigger when the user says 'catch up' or 'catch me up' to triage an old thread, report status, or modernize work.
---

# Catch up

Get the user back into flow on an existing thread with minimal cognitive load, or clear it out if the work is no longer needed.

An explicit `"catch up"` or `"catch me up"` request authorizes:
- On **CONTINUE**: checking base-branch drift, rebasing an existing feature branch onto freshly fetched base, verifying preserved intent with `git range-diff`, running focused checks, and pushing that feature branch with `--force-with-lease` when no rewrite or new behavior change is introduced (new behavior changes or rewrites still stop for review and publication gates).
- On **DROP**: executing the close, notify, cleanup, and settle steps below on repositories owned by the operator. On external or third-party repositories not owned by the operator (or whenever ownership is unclear), present a brief summary of the proposed actions and ask for a quick approval before closing, commenting, or settling.

If the user is only asking a read-only status question without wanting mutations, default to reporting the ELI5 without pushing or mutating external state. Never push to `main` (or the default branch), force-push `main`, or merge or close a teammate's PR. Keep GitHub comments concise, evidence-backed, and free of private details, using verified human-readable model attribution only when requested.

## 1. Check if the work is still needed

Fetch latest `origin` and verify against live GitHub and the current default branch:

- Was our PR already merged or closed?
- Does the problem still exist on the default branch (not fixed, removed, or obsoleted by newer architecture)?
- Is a teammate already further along (merged fix or further-along open PR)?
- Is it still significant enough to deserve the user's attention?

Choose **DROP** only when the evidence is clear. Choose **CONTINUE** when the work is still needed or when dropping is a borderline call.

## 2A. DROP: close, notify, clean up, settle

Check repository ownership before mutating external state:

- On repositories owned by the operator, proceed directly through the steps below.
- On external or third-party repositories not owned by the operator (or whenever ownership is unclear), present a brief summary of the proposed closes, teammate comment, resource teardowns, and settle action, and ask for a quick approval before executing them.

1. **Close:** Close this thread's open PR(s) and obsolete issues we opened, with a one-line reason. If closing in favor of a teammate's *open* PR, leave the shared bug/feature issue open for their PR to close.
2. **Notify:** If closed in favor of a teammate's open PR, comment on their PR saying ours (link it) was closed in favor of theirs and asking them to let the user know directly if theirs won't merge.
3. **Clean up:** Stop task-started processes and resources (dev servers, watchers, tunnels, preview processes, temp databases/branches) strictly by recorded handle (task ID, PID after checking its command line, DB/branch name). Never kill or delete by port, process name, or pattern. Leave shared data, unhandled items, and user-owned dirty worktree files untouched and note them. In T3 Code, call `unwatch_pull_request` if watching.
4. **Settle:** Only if every close and comment succeeded, call `t3_thread_organize` with `settle` as your last tool call when in T3 Code, then post a brief receipt. On any failure, report the blocker and leave the thread unsettled.

## 2B. CONTINUE: modernize and ELI5

1. **Modernize:**
   - Check base-branch changes since divergence for conceptual conflicts (changed APIs, invariants, or deleted/moved paths). A clean rebase does not prove the implementation still fits.
   - If the goal still holds but the implementation no longer fits, stop before pushing and note the smallest credible rewrite in the ELI5.
   - Otherwise rebase the feature branch onto the freshly fetched base (use a disposable worktree if the active checkout has uncommitted user edits), verify intent with `git range-diff`, run focused checks for the touched area, and push the feature branch with `--force-with-lease` against the pre-rebase head SHA. Never push to `main` or the default branch.
   - With no PR yet, rebase a clean local feature branch onto latest base and leave dirty edits untouched.
2. **ELI5:** Leave the thread unsettled and summarize in plain English so the user can scan it in 15 seconds (no commit logs or diff play-by-play; make any waiting user call decidable from this reply alone):
   - **What this is:** one sentence on the problem and why it still matters.
   - **Where it's at:** PR/issue link, what is built, rebase/rework status, and live CI/review state.
   - **What's left:** 1 to 3 bullets on actual blockers or remaining work.
   - **Next step:** one concrete action or single decision, recommendation first, with the key tradeoff or risk so the user can decide immediately.
