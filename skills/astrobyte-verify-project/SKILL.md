---
name: astrobyte-verify-project
description: Create or maintain a project-local skill proving real CLI, API, UI, service, model, pipeline, or deployment behavior. Use when verification is missing or its map has drifted.
metadata:
  opencode/autoinvoke: "false"
---

# Astrobyte verify project

## Discover

Interview the repository before the user. Find:

- primary user and operator surfaces
- setup and launch commands
- health checks and required services
- representative features and data paths
- observable evidence for success and failure
- cleanup and idempotence requirements
- existing tests, smoke scripts, browser flows, benchmarks, and golden artifacts

Ask the user only for choices the repository cannot reveal.

## Create

Create `.agents/skills/verify-<project>/SKILL.md` with:

1. prerequisites and doctor checks
2. deterministic launch steps that reach a genuinely usable state from an empty data directory (including migrations and seed steps; a green health endpoint alone does not prove usability)
3. a feature map from capability to exact drive action and evidence; never weaken a journey when seed data lacks a precondition (fail and record it under Gotchas instead)
4. focused verification commands
5. real-surface checks for CLI, HTTP, browser, model, artifact, or deployment as applicable; when proving in a stand-in (container vs VM, local vs remote), explicitly list every setup step not covered by that stand-in
6. cleanup and recovery
7. known expensive checks and when to run them

When the project needs human acceptance before merge, also define one revision-identifiable preview path reachable from the operator's browser or device (for example Tailscale Serve or HTTPS rather than an unresolvable internal `.local` hostname behind a firewall): a private web URL, mobile install link, desktop artifact, CLI invocation, or API smoke target. Include readiness evidence, access boundaries, the exact revision under test, and cleanup. Prefer an existing private project path over adding a hosted preview service.

Use relative paths and portable commands. Keep secrets and machine-specific values in environment variables or local configuration.

## Maintain

1. Compare the feature map with current source, routes, commands, configs, and docs.
2. Drive every mapped feature in one live session when affordable.
3. Correct only drift proven by source or runtime evidence.
4. Add newly important features and remove paths that no longer exist. Retire or update old verification scripts (`verify_*.py` or similar) whenever the target UI or CLI surface is replaced so dead scripts never stay unwired in the repo.
5. Run the updated skill from a clean starting state.

The work is complete when another agent can reproduce the verification without undocumented knowledge and every mapped claim has observed evidence.
