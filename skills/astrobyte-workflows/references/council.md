# Explicit council

Council runs only when the operator requests it. Establish whether the task is review, exploration, or implementation with review. An audit-only request authorizes inspection; known findings do not authorize implementing fixes.

## First use on this system

1. Discover the current host's actual read-only delegation and model routes. A model's public name does not establish access.
2. Run `scripts/workflow_state.py council show --harness <host>`. If no selection exists, ask for the council members from available routes, preferring provider diversity across the models the host actually offers (never inherit the builder model silently into evaluator seats, and never guess a model or install another harness silently). Confirm the saved roster occasionally and on new projects as models change.
3. After the choice, save it with `council set --harness <host> --input <approved-json>`. The input is an object containing `members`, each with `model` and `route`, and optional `label` and `provider`. Store actual offered model identifiers and route labels, never credentials or shell commands. The helper's `--help` describes its arguments.
4. On later runs, verify each saved route is still available. A missing member requires a replacement choice or permission to run with a smaller council. Local route selections do not travel with portable personal policy.

## Review rounds

Give the selected members the same intent, revision, mode, threat model, acceptance evidence, and excluded scope. Delegates stay read-only and do not start more reviewers. When implementation is in scope, address open PR comments, fix known issues, and run relevant checks before dispatching council so members review the updated change; for audit-only requests, disclose known findings without implementing unrequested fixes.

On multi-PR or risky changes, consider running one fast independent pass first (for example Sol) to clear cheap mechanical and fail-open bugs before spinning up the full multi-model council.

Verify each member's findings against the actual code as soon as that result arrives instead of waiting idle, while never editing scoped files until every active reader finishes. Tell members to separate ephemeral fix proof from permanent CI tests and to flag redundant or low-value tests.

Use the effective `council_round_limit`, default three. One round is a review pass by the selected members over the agreed revision. Default to evidence-backed findings, disagreements, and limits (`PASS`/`BLOCK`) rather than scores. When the operator explicitly requests a **scored hill-climb** (for example multi-phase cleanup), use the agreed weighted rubric and allow documented lead pushback when a suggestion conflicts with the spec or threat model. Stop immediately and check with the operator if review changes start inflating the PR meaningfully (more than ~20%).

After authorized fixes, focus later rounds on changed material and unresolved findings. For prototypes and exploration, uncommon, unobserved error handling is non-blocking unless it prevents the intended result or the operator asks.

At the cap, show resolved findings, remaining disagreements with evidence, current revision, blockers, and available usage. Ask whether to continue for two more rounds, finish with disagreements recorded, or narrow the question. Honor another bounded extension if selected; do not reset the budget automatically. Keep effort at the host default unless explicitly configured.

A completed report with disagreement is valid. It does not claim consensus or satisfy another gate. Reuse a council member's Sol verdict for `astrobyte-review` only when that configured reviewer received the required brief and returned its required verdict for the current change. Council alone grants no publication or merge authority.
