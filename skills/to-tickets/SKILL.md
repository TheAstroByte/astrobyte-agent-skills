---
name: to-tickets
description: Break a plan, spec, or conversation into vertical tracer-bullet tickets with explicit blocking edges, for local files or the configured issue tracker.
disable-model-invocation: true
metadata:
  opencode/autoinvoke: "false"
---

# To Tickets

Break a plan, spec, or conversation into **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

## Process

### 1. Gather context

Work from the current conversation context. If the user passes a spec path, issue number, or URL, read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, inspect the current state. Use the project's domain glossary (`GLOSSARY.md`) and respect ADRs in `docs/adr/`. Look for prefactoring opportunities: "make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets:

- Each slice cuts a narrow but complete path through every required layer (schema, logic, API, UI, tests): vertical, not a horizontal slice of one layer.
- Each completed slice is demoable or verifiable on its own.
- Each slice fits cleanly in a single fresh agent session.
- Prefactoring comes first.

Declare each ticket's **blocking edges** (tickets that must complete before it starts). A ticket with no blockers is on the **frontier** and can start immediately.

**Wide refactors are the exception to vertical slicing.** When one mechanical change (renaming a column, retyping a shared symbol) fans across many callers so no vertical slice can land green alone, sequence it as **expand–contract**:
1. **Expand:** add the new form beside the old so nothing breaks.
2. **Migrate:** move callers in batches sized by blast radius, each batch blocked by expand, keeping CI green batch to batch.
3. **Contract:** delete the old form once no caller remains, blocked by every migrate batch.

### 4. Quiz the user

Present the proposed breakdown as a numbered list showing **Title**, **Blocked by**, and **What it delivers**. Ask whether the granularity, blocking edges, and splits feel right, and iterate until approved.

### 5. Publish the tickets

Write the approved tickets to the destination agreed with the user (confirm before publishing to an external tracker):

- **Local files:** write one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01` in dependency order (blockers first).
- **Configured issue tracker (GitHub, Linear, etc.):** publish one issue per ticket in dependency order (blockers first), using native blocking links where available or an explicit `## Blocked by` section otherwise. Link sub-issues to the parent spec without modifying or closing the parent.

Avoid brittle file paths or full code snippets. Exception: inline a concise, decision-rich excerpt from a prototype (schema, state machine, type shape) when prose is less precise.

<local-ticket-template>

# <NN>: <Ticket title>

**What to build:** the end-to-end behaviour this ticket makes work from the user's perspective.

**Blocked by:** blocking ticket numbers/titles, or "None (can start immediately)".

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2

</local-ticket-template>
