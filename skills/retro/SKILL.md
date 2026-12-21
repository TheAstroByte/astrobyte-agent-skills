---
name: retro
description: Conduct a retrospective on a coding session to improve agent navigation, checks, standards, tooling, and information access.
disable-model-invocation: true
metadata:
  opencode/autoinvoke: "false"
---

The user has asked for a **retrospective**. Suggest concrete improvements to the coding agent's **environment** to improve future runs.

## Steps

1. Read `../writing-for-agents/SKILL.md` (or invoke `writing-for-agents`) for the style guide to steering files.

2. Read the primary sources for the session the user specifies. This may mean inspecting session logs, transcripts, or git history on this machine. If the user does not specify a session, default to the current one.

3. Look for candidates for improvement in these categories:

- **Navigation**: how easy was it for the agent to find the right files? Are there hidden dependencies between files? Would a **navigation pointer** make it easier? _Use when_ the session took a long time to find a piece of information.
- **Automated checks**: are there automated checks that could catch errors the agent made? Linting, typing, tests, filesystem linters? Read the repo's own check commands first (`package.json`, `pyproject.toml`, Makefile, CI workflow), so a check that already exists but sits unwired or silently broken is the finding, not a reinvention. A repo with no **guardrail** (no pre-commit hook and no CI job running its lint, typecheck, or test command) is itself a finding. _Use when_ the agent made a mistake an automated check could have caught, or the repo has no guardrail at all.
- **Coding standards**: should the **reviewer** be given a new rule to enforce, or should an existing rule be removed or clarified? Classify the violation first: a **mechanical** one (a fixed syntactic pattern, a banned API, an import shape, a file-location rule) gets a deterministic check: a custom linter rule, a pre-commit hook, or a CI job, whichever the repo's language and existing guardrail make cheapest. Default to building the check over writing prose. Reserve written review standards for genuine **judgement calls** (cross-file consistency, design fit, anything no guardrail can substitute for). _Use when_ review failed to catch a mistake.
- **Global and repo steering files**: are there steering instructions in `AGENTS.md` / `CLAUDE.md` that belong in review standards or automated checks instead? _Use when_ steering files are large.
- **Tool economy**: did the agent make expensive tool calls that could be streamlined? Is any custom CLI or MCP tool token-inefficient? _Use when_ the agent made an expensive tool call.
- **No-ops**: look for instructions in steering files that do not modify the agent's behavior. _Use when_ steering files are large and unwieldy.
- **Information access**: look for opportunities to increase the agent's access to information, such as teeing dev server logs or read-only access to third-party services. _Use when_ a crucial piece of information was unavailable to the agent.

4. Present these candidates to the user in order of severity. Apply changes only after the user approves them.

## Reference

### Implementation vs review

All work goes through two stages: implementation and review. The implementation agent carries the highest **context pressure** (exploration, writing code, debugging). The review agent has lower context pressure because it reads a focused diff. Keep review-only standards out of always-loaded implementation prompts where possible.

### Files

- `CLAUDE.md` / `AGENTS.md`: pushed into every agent's context window. Keep them short, mostly **navigation pointers** to other files.
- Review standards and docs: consulted on demand when reviewing or working in that area. Link to existing docs before writing new ones.
- Skills: use skills for reusable procedures or user-invoked commands. Follow `writing-for-agents`.
