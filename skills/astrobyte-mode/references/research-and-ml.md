# Research and ML playbooks

## Investigation

1. State the question and the evidence that can answer it.
2. Inspect code, history, docs, data, logs, and runtime state as relevant.
3. Separate observations from inference.
4. Return the answer, confidence, and the smallest unresolved uncertainty.

Complete when every material claim has a source or observed artifact.

## Research

1. Define the decision the research must support.
2. Prefer primary sources, current official documentation, and live local inspection (installed package versions, model `config.json`, actual runtime capabilities) before claiming a feature or hardware path is unsupported.
3. Compare alternatives against explicit constraints. When evaluating an external playbook, framework, or spec, include an explicit **"Do Not Build / Hard Skips"** table so rejected complexity stays out of scope.
4. Save durable findings when another agent or future task will reuse them.

Complete when the decision can be made without repeating the source search.

## Prototype

1. Name the uncertain design question.
2. Build the cheapest disposable artifact that exposes the answer. When the question is whether logic feels right, or what a UI should look like, use the `prototype` skill.
3. Compare 2 to 3 candidates when one attempt would lock in an arbitrary shape.
4. Record what transfers to production and discard accidental prototype structure.
5. Graduating the prototype to `durable` starts with a sketch of the pull-request series.

Complete when evidence resolves the question or identifies the next discriminating experiment.

## Hill-climb

1. Freeze the target metric, guardrails, evaluation data, and compute budget. Vet the measurement harness with `benchmark-checklist` before freezing it so each iteration logs error counts, work-ran checks, and the active limiter.
2. Establish a reproducible baseline. Unload resident local models before unified-memory or device probes, isolate CPU compatibility grading from concurrent GPU memory hogs, and disable unintended outbound network calls (such as cost-map lookups) in offline sandboxes.
3. Change one hypothesis-bearing variable or one coherent treatment at a time. Label every ablation variant with *all* active flags and toggles so bundled changes are never misattributed to a single knob.
4. Run a cheap validity check before the full experiment, and keep builder/eval test loops scoped to changed seams instead of running the entire test tree every round. When changing batching, padding, or samplers, check end-to-end eval metric parity rather than loss alone.
5. For local reasoning models or self-orchestrated hill-climbs (fresh read-only context), test `low` vs `high` reasoning effort early to avoid multi-compaction read loops.
6. Accept a change only when the target improves without violating guardrails.
7. Record hypothesis, configuration, run count, spread, limiter, cost, and decision.
8. Commit each accepted win separately. Revert or isolate rejected trials.

Reserve untouched test data for final confirmation. Complete at the target, budget boundary, or exhausted high-value hypotheses.

## Prompt, model, or skill eval

1. Preregister representative tasks, blinded scoring criteria, and the decision rule. Run a small pilot to detect ceiling/floor saturation and upgrade saturated suites before comparing strong candidates.
2. Preserve an unmodified control, a negative control or ablation where informative, and multiple replicates (`k >= 2` / `pass^k`) under equivalent tools, context, and budgets.
3. Run deterministic checks before LLM judges; calibrate judges with a false-approval specificity floor alongside agreement, order-swap pairwise prompts, and audit transcripts for contamination or adherence failures.
4. Score correctness, supervision, cost, latency, and failure severity on an intention-to-treat basis (never silently drop failed runs).
5. Inspect regressions by task class before choosing a winner, and present interactive visual comparisons when comparing more than three stacks.

Complete when the chosen variant wins on the declared decision rule and its regressions are understood.
