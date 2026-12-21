---
name: astrobyte-review
description: Independent review of a change before a push or PR, with a PASS or BLOCK verdict. Use for PRs, branches, diffs, risky artifacts, or adversarial review.
metadata:
  opencode/autoinvoke: "false"
---

# Astrobyte review

1. Fix the comparison point and gather the complete diff or artifact set.
2. State the intended outcome from the request, issue, spec, commit history, and code.
3. Read repository standards and affected contracts. Resolve delivery and review preferences from this skill's `scripts/runtime_config.py --project <project-root>` and [configuration.md](references/configuration.md). Missing local configuration uses the packaged [review policy](references/review-policy.json) without onboarding. Apply current instructions and project evidence before personal defaults.
4. Review these axes:
   - intent and acceptance criteria
   - correctness and edge cases (check fail-closed defaults so missing adapters, scorers, unmetered usage, or truncated inputs never pass silently; check static vs candidate-executed evidence; check mutable vs frozen split integrity; check exact caller/callee method names and API key/value contracts against definitions; check pinned/immutable contract files)
   - data integrity, provenance, and migrations
   - security and trust boundaries
   - public interfaces and compatibility
   - bloat (cut unused fields, speculative config, defensive complexity outside the active threat model, and redundant or low-value tests; see `../astrobyte-mode/references/principles.md` when installed)
   - tests and real-runtime evidence (prefer run-proven findings over style speculation; separate ephemeral fix proof from permanent CI tests so narrow fixes or UI polish with proof are not penalized for omitting redundant permanent tests)
   - documentation and operational recovery
   - PR text. Describe the change and its verification for repository reviewers. Remove internal workflow narration and unrelated setup advice while retaining material code risks and verification limits.
5. Run a focused proof for any high-impact finding that can be checked cheaply.
6. In `durable` and `production` modes, run the review gate before an agent-created pull request or push, scaling depth to consequence (one lightweight independent check for tiny or inconsequential edits, standard independent review for normal changes, and a second reviewer or explicit council for high-risk or broad changes; skipping applies only in `explore`/`prototype` or on an explicit operator waiver). In `explore` and `prototype`, run it when the operator asks for a review.
   - Start with the packaged review policy. Apply the returned `working_agreement_layers` in order, including their review instructions. Portable differences precede legacy local agreements; local deltas follow them. Apply higher-priority machine, project, and task preferences afterward. Resolve the reviewer against the models and independent read-only routes the current harness actually offers (never inherit the builder model silently into evaluator seats). An explicit reviewer requirement from the task, project, or machine configuration wins. Otherwise run this skill's `scripts/reviewer_state.py show --harness <harness>`: use a saved choice when its route is still offered. On first use, or when the saved route is gone, list the offered models, recommend the newest Sol, and ask the operator to confirm or choose another independent reviewer before the first review call. Save the approved choice with `scripts/reviewer_state.py set`. Never substitute a model silently. An explicit requirement stays binding; when it cannot be met or no independent route exists, report the blocker and keep the gate pending. The push or pull request waits for a current independent `PASS`. Read [reviewer-dispatch.md](references/reviewer-dispatch.md) for dispatch. Missing configuration uses the public preference; self-review never satisfies this gate.
   - Send that reviewer one read-only strict brief: the intent, delivery mode, active threat model, comparison point, diff (for local or smaller read-only reviewers, pass compact diff plus failing checks at low effort to avoid compaction read loops), and any external feedback the change must satisfy. State measured tolerances accurately rather than overclaiming `"bit-identical"` parity unless proven bit-for-bit. When exploratory work is explicitly framed as draft or reference code, state that scope and record caveats rather than chasing production perfection. Ask for a first line of exactly `PASS` or `BLOCK`, followed by findings with file locations. Any other reply has not passed, and never infer a verdict from the wording. Ask the reviewer once for its verdict; if the second reply is also unclear, report the gate pending and the push or pull request waits.
   - On `BLOCK`, when this run is also implementing the change, filter findings against the active threat model and fix concrete bugs (re-verifying against tests and spec so reviewer edits never introduce regressions). When a finding conflicts with the spec, a cited pattern, or a human reviewer's instruction, send that evidence back and ask for a re-ruling. Hold only for real regressions or user-hit bugs introduced on the head, not pre-existing base issues or speculative nits. The reviewer stays read-only.
   - A fresh review must return `PASS`. Allow up to three blocked rounds for concrete narrow bugs, and stop after Round 1 to check with the operator if fixes expand the diff past ~20%, chase speculative nits, or repeat denylist patches instead of switching to an allowlist or cleaner boundary.
7. Synthesize as lead reviewer. Deduplicate findings and account for missing context.

Start the report with a decision layer that states:

- the practical problem;
- the smallest recommended action;
- why it works;
- what remains risky or unproven;
- the exact decision or action required from the operator.

Keep detailed findings and evidence below that layer or behind artifact links.

Classify each item:

- `act`: blocks correctness, safety, data integrity, or the requested outcome
- `consider`: real tradeoff that may be worth addressing
- `note`: valid context with low present impact
- `dismiss`: incorrect, unsupported, or out of scope

Lead with `act` findings ordered by severity and include file or artifact locations. State when no actionable findings remain. Do not apply changes unless the user also requested implementation.
