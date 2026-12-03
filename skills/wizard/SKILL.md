---
name: wizard
description: Generate an interactive bash wizard for manual setup steps only a human can perform, such as credentials, CI secrets, third-party dashboards, or one-off cutovers.
disable-model-invocation: true
metadata:
  opencode/autoinvoke: "false"
---

# Wizard

A **wizard** is a bash script that walks a human, step by step, through a manual procedure that is tedious to do by hand and tedious to re-explain every time. It opens each URL, says exactly what to click and copy, captures the values, writes them where they belong (`.env`, GitHub secrets), confirms at every stage, and shows how many stages remain.

The UX is already solved by [template.sh](template.sh): stage-by-stage progress, confirmation gates, cross-platform URL opening (including WSL), hidden secret entry, idempotent `.env` upserts, `gh secret`/`gh variable` writes, and a closing summary. **Your job is only to scope the procedure and author its stages.** Keep the library above the `STAGES` marker unchanged.

A wizard is ephemeral by default: built for one run, saved to a scratch or `scripts/` path, and deleted when the job is done. Commit it only when the user wants a repeatable setup path that should live in the repo.

## Process

### 1. Scope the procedure

Work out every manual step the human must take and every value captured along the way. Read the repo first, do not ask cold:

- For setup: `.env`, `.env.example`, `.env.*`, `README`, `docker-compose*`, framework config, and `.github/workflows/*` (every `secrets.*` / `vars.*` reference is a value the wizard must produce).
- For a migration or transition: the current state, the target state, and the irreversible actions between them.

Show the user the ordered list of stages and the values each produces, and confirm before writing the script.

**Done when:** every stage is named in order, and for each captured value you know (a) where the human gets it, (b) where it is written (`.env`, a GitHub secret, both, or nowhere), and (c) whether it is secret (hidden entry) or public.

### 2. Map each stage's journey

For each stage, write the precise path a human follows: which URL to open, what to do there, where a value is shown, and which variable it fills (for example, "Dashboard -> Developers -> API keys -> Reveal test key -> copy"). Where you do not know the current UI or exact command, say so and ask the user or check the docs; never invent steps.

**Done when:** every stage traces to concrete instructions a stranger could follow.

### 3. Author the wizard

Copy `template.sh` to the target path. Replace the example stage with one `stage` per step, in dependency order. Use the library helpers: `stage`, `say`/`step`, `open_url`, `ask`/`ask_secret`, `write_env`, `set_secret`/`set_var`, `pause`/`confirm`. Set `TOTAL_STAGES` to the number of stages you wrote.

Hold the bar the template sets: open the URL before asking for its value, use `ask_secret` for anything secret, `write_env` every persisted value, `set_secret` only the values CI actually needs, and `confirm` before any irreversible action. Keep each `stage` to one focused task. Leave the library above the marker untouched.

### 4. Verify and hand off

- Run `bash -n <script>` and `shellcheck` if available.
- Run `chmod +x <script>`.
- Do not run it end-to-end yourself (it opens browsers and blocks on human input). Trace it statically instead: verify every value from step 1 is captured and lands where step 1 said, and every `set_secret` name matches CI references.
- Tell the user how to run it. Commit it and link it from the README only if the user wants a repeatable setup path.
