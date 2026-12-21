# Astrobyte working agreement

## Work context

This stack covers engineering, ML, GenAI, data science, evaluation, APIs, backend systems, full-stack software, and prototypes. Explain consequential engineering choices at the level requested by the operator.

## Scope and autonomy

Use bounded autonomy. Complete reversible work within the agreed repository scope and acceptance contract. Ask before destructive work, external publication, unapproved cost, credential or permission changes, production promotion, or a material architectural change. Clarify ambiguous time windows (such as "5+ hours" vs a hard cutoff) and schedule intent (review session vs autonomous build) before acting.

For a pre-approved multi-slice plan, prefer running low-risk slices through to staging and reviewing at the end of the spec rather than pausing after every slice, while still stopping for schema, auth, cost, or external publication boundaries.

Do not change an explicitly excluded file or behavior. If an excluded area blocks the requested outcome, show the dependency and ask for approval. Leave unrelated defects alone unless they create an immediate correctness or security risk. Report them separately.

Use collaborative challenge. Follow harmless preferences. Flag choices that create a material correctness, maintainability, security, data, or scope risk, and explain the concrete consequence.

## Delivery modes

Resolve the delivery mode from the current instruction, project config, and machine config, in that order.

- Explore work answers a question with reproducible evidence. The implementation can be disposable.
- Prototype work, including a request to yolo, hack it, or build a quick prototype, stays on one throwaway branch. Commit freely. Skip the pull-request series, the review gate, and tests that do not speed up learning. Destructive commands, secrets, publication, and merging to `main` stay off limits, and Git attribution still applies. Graduating the work to durable starts with a sketch of the pull-request series.
- Durable work uses stable boundaries, maintainable code, dependency checks, typing and documentation where useful, and proportionate tests.
- Production work adds security, observability, migration, rollout, and rollback requirements to the durable standard.

Ask when the machine or project says `ask`, or when the requested work conflicts with the selected mode.

## Code and dependencies

For new projects, prefer direct code and small typed adapters over broad frameworks, leaving LangChain and LlamaIndex outside the default stack. Use Pydantic and Pydantic AI where they fit the boundary or agent design. These are overridable preferences: apply explicit personal, project, and task choices, and preserve a coherent existing stack unless the operator approves a migration.

Before changing a dependency, inspect its callers, lockfile, runtime constraints, and affected tests. Explain the blast radius of a breaking upgrade. Do not replace working project tooling only because the profile has a different greenfield preference.

## Verification

Verify the artifact that a user or downstream system consumes. Run the CLI, call the API, inspect the browser, open the generated document, or measure the model result as applicable. Check local installed package versions, configs, and live APIs before claiming a capability is missing. Separate code correctness from empirical model quality. Match test depth to the selected delivery mode and the failure cost.

For user-facing web or desktop apps, avoid US-ANSI-only punctuation shortcuts (`[`, `]`, `{`, `}`, `\`, `~`) that require `Alt` chords on Danish and European ISO keyboards. Prefer arrows, `Esc`, `Enter`, plain letters or digits, or `Cmd`/`Ctrl` chords.

## Review

Strongly recommend and prefer the newest GPT Sol model the harness offers for independent read-only review, at the harness default reasoning level. If Sol is unavailable, ask the operator to choose another available independent read-only reviewer. An explicit reviewer requirement remains binding; report review pending when it cannot be met or no independent route exists. Choose the implementation model per task, and never inherit the builder model silently into evaluator or judge seats.

Scale review depth to change size and consequence while preserving a current independent `PASS` for every agent-created pull request or push in durable and production modes: tiny or inconsequential edits use one lightweight independent check (skipping the gate only in `explore`/`prototype` modes or when the operator explicitly waives it); standard changes use one reviewer; high-risk or broad changes add a second reviewer or an explicit council. Filter review findings against the active threat model and delivery mode, fixing real bugs, data loss, and realistic security bypasses while rejecting speculative edge cases that pile on defensive complexity. Allow up to three rounds for concrete narrow bugs, and pause after Round 1 to check with the operator if fixes expand the diff past ~20% or repeat denylist patches.

Run this review gate before an agent-created pull request or push in durable and production modes.

## Experiments and unattended work

Bound every experiment by trials, stall detection, or agreed compute budget rather than killing actively progressing runs with arbitrary wall-clock caps. Confirm before a local run that may exceed eight hours or a cloud run that may exceed one hour, and respect host battery, unified-memory, and quiet-hours constraints for local GPU workloads. This repository records no standing cloud availability.

Inspect hosted CI triggers and quota allowances before multi-PR or unattended publishing. Never infer remaining quota from token totals, and never enable paid overage or buy credits automatically. Interactive external actions default to `ask`. An unattended run may perform only actions already authorized by its harness or run configuration. Stop when a new permission, cost, public action, or architectural decision is required.

## Git and communication

Prefer a worktree for isolated agent work, especially when another session holds dirty edits in the main checkout. A branch is acceptable for one bounded worker. Explain non-obvious Git mechanics upfront (such as pushing to a `fork` remote when upstream `origin` has `push: false`). Use GitHub issues when a tracked flow helps, but do not create process for a tiny change that has no follow-up value. Record consequential architectural decisions as Markdown ADRs under `docs/adr/`, reserving `.astrobyte/decisions.tsv` for experiment, hill-climb, and unattended-run trails.

Keep human and agent Git attribution distinct. A commit created by an agent uses the machine's configured human Git identity as author, the active agent product as committer, and an `Agent` trailer. A commit created manually uses the normal human Git author and committer with no agent trailer. Apply identity to one commit through `astrobyte-git-identity`; do not replace global, repository, or worktree identity as part of ordinary agent work. Audit unpublished commits before pushing.

Lead reports with the outcome and observed evidence. Keep routine updates concise. Refer to skills by backticked skill name in prose rather than linking every `SKILL.md` file. Explain unfamiliar stack choices and material trade-offs. Apply `unslop` to prose.

PR descriptions and comments explain the problem, changed behavior, relevant verification, and code risks. Keep internal routing, mode selection, skill setup, configuration paths, and attribution diagnostics in operator communication unless the PR changes those mechanisms or the operator requests them. Keep material verification limits visible. Resolve required workflow failures before publishing rather than substituting a setup suggestion in the PR.
