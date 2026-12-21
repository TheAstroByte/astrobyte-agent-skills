# Build and debug playbooks

## Feature, API, or full stack

1. Name the user-visible outcome and the primary data shape.
2. Inspect existing seams and public contracts.
3. Use `astrobyte-architect` when the work crosses a meaningful boundary.
4. Ship one pull request by default. When the feature spans separable components, sketch the series first: one line per pull request, in dependency order, smallest viable pull request first, and ask the operator whether they want serial PRs (pause after each) or a PR stack. Confirm the sketch with the operator. Use an isolated git worktree when another session holds dirty edits in the main checkout.
5. Keep each slice narrow (roughly 8 to 10 files max; split larger sweeps such as CSS tokens before component edits so slices finish inside build timeouts). For serial PRs, plan, build, review, and open one PR at a time. For a pre-approved multi-slice spec, low-risk slices may proceed to staging with one end-of-spec review, pausing mid-series only for schema, auth, cost, or external publication boundaries. Name the files each unit may touch and check the diff against that list.
6. When a reviewer or the repository points to an existing implementation, copy it and prove the copy with a diff against the source.
7. Implement a thin vertical slice (tracer bullet) through storage, logic, API, and UI as required, declaring explicit blocking edges between dependent slices so each slice is independently verifiable.
8. Validate untrusted input at boundaries and preserve authorization, provenance, and error contracts.
9. Verify the real interface and update tests, docs, and examples that describe changed behavior.

Complete when the requested path works end to end and adjacent contracts remain proven.

## Bug

1. Reproduce the symptom with the smallest trustworthy loop. When server logs or SSH are unavailable (external-only diagnosis), pause competing retries and isolate via auth, malformed-input, method, and timing probes (`401`/`400`/`405`/`404`/`500`, TCP vs TLS vs HTTP) plus live read-only API inspection before asking the operator for `sudo` or credentials.
2. Minimize the failing input or path.
3. Form competing hypotheses and instrument the discriminator.
4. Trace the cause across boundaries instead of patching the last visible symptom.
5. Add a regression test when the seam is clear and affordable.
6. Fix the cause, run the reproduction, then run affected regression coverage.

Complete when the original reproduction is green and the causal explanation fits the evidence.

## Performance

1. Measure the user-relevant baseline and preserve the trace or benchmark.
2. Locate the dominant cost with profiling or instrumentation.
3. Change one bottleneck at a time.
4. Re-measure with equivalent inputs and environment.
5. Check correctness, resource use, and tail behavior.

Complete when the target improves against baseline without a material regression.

## Refactor or migration

1. State the invariant behavior and target structure.
2. Prove current behavior at the affected boundary.
3. Remove dead paths that obscure the target.
4. Move callers in verifiable units. For wide mechanical refactors whose blast radius prevents a single green vertical slice, sequence as **expand–contract**: add the new form beside the old, migrate callers in green batches, then delete the old form once no caller remains. Preserve compatibility only when it is an explicit requirement.
5. Delete obsolete paths once their callers are gone.
6. Verify behavior, documentation, and operational rollback.

Complete when callers converge on the target structure and the old path is either removed or deliberately supported.

## Documentation sites

When writing, restructuring, or auditing a project documentation site:

1. **One home per fact:** each concept, guide, or reference entry owns one canonical home; every other page links there with at most a one-line gloss so behavior updates stay a one-place edit.
2. **Learning-graph order:** in onboarding and Learn docs, introduce each concept before relying on it (avoid forward mentions that create cycles).
3. **Automated doc checks:** enforce what a machine can verify in CI — code examples checked against live source, coverage of public exports, internal link resolution, and redirects for moved URLs. Reserve human/agent review for prose quality and reading order.
