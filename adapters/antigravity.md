# Antigravity adapter

Install portable user skills in `$GEMINI_HOME/config/skills/`, defaulting to `~/.gemini/config/skills/`. The Antigravity App, CLI (`agy`), and IDE all read this personal skills folder, so one copy reaches every surface on the machine. Antigravity does not read `~/.agents/skills`, so the shared Codex, OpenCode, and Mistral Vibe copy is invisible to it, and it needs its own copy.

Antigravity scans `skills/` one level deep: each skill folder must sit directly inside it. The CLI also reads `~/.gemini/skills/` and `~/.gemini/antigravity-cli/skills/`, and the IDE also reads the legacy `~/.gemini/antigravity/skills/`. The App reads none of these, so the installer writes only to `config/skills/`. Gemini CLI shares `~/.gemini/skills/`, so the installer leaves that folder alone.

The installer owns `$GEMINI_HOME/config/rules/astrobyte-routing.md`, a global rule with `trigger: always_on` frontmatter. Antigravity silently drops a rule file that has no frontmatter or an unknown `trigger`. A separate file keeps your own `~/.gemini/GEMINI.md` and `~/.gemini/config/AGENTS.md` untouched, and keeps Gemini CLI, which also reads `~/.gemini/GEMINI.md`, out of the change. See [Routing](../docs/routing.md).

`GEMINI_HOME` moves every personal customization folder. A host that launches Antigravity with its own `GEMINI_HOME` reads skills and rules only from that home. Either run the installer with the same `GEMINI_HOME`, or point that home at the default install with personal discovery manifests. Write absolute paths, because Antigravity does not expand `~` in manifests:

```json
// <host GEMINI_HOME>/config/skills.json
{ "entries": [{ "path": "/absolute/home/.gemini/config/skills" }] }

// <host GEMINI_HOME>/config/rules.json
{ "entries": [{ "path": "/absolute/home/.gemini/config/rules", "include_only": ["astrobyte-routing.md"] }] }
```

Skills appear as `/skill-name` slash commands, and the model also loads them on its own from their descriptions. Antigravity documents only the `name` and `description` frontmatter fields, so it may not enforce `disable-model-invocation`. The management skills (`adopt-skill-stack`, `setup-astrobyte-skills`, `update-skill-stack`) rely on their descriptions and the routing rule to stay explicit. In the CLI, run `/skills reload` or start a new conversation after installing.

Delegation uses Antigravity native subagents (`invoke_subagent`, well-suited for parallel read-only Helium discovery/audit swarms) or `delegate_task` when running inside T3 Code and targeting another provider, explicit settings, or an isolated worktree; custom agents live in `config/agents/`. When running in T3 Code and presenting visual comparisons or charts, use `html_preview` followed by `html_render`. Keep always-on rules compact so they stay comfortably inside Antigravity's per-file (`24,000` bytes) and aggregate (`20,000` tokens) rule budgets. The review gate uses a read-only subagent or cross-provider delegate only when it offers the configured reviewer model. Otherwise the push or pull request waits. See [`reviewer-dispatch.md`](../skills/astrobyte-review/references/reviewer-dispatch.md).

Start a new conversation and confirm that the skill list includes `astrobyte-mode` and that the routing rule is in context. Copying files does not prove activation. Official documentation: https://antigravity.google/docs/skills, https://antigravity.google/docs/rules, and https://antigravity.google/docs/customization-discovery
