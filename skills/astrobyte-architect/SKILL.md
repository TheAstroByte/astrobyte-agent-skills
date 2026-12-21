---
name: astrobyte-architect
description: Settle data shapes, interfaces, ownership, and test seams before building. Use for new subsystems, API boundaries, shared state, or cross-stack features.
metadata:
  opencode/autoinvoke: "false"
---

# Astrobyte architect

1. Read the current callers, contracts, data models, and repository conventions.
2. Write the primary usage from the caller's point of view.
3. Name the domain objects, identifiers, states, invariants, and transitions.
4. Mark trust boundaries and ownership of persistence, concurrency, retries, and errors.
5. Sketch the smallest public signatures and module tree that support the usage.
6. Identify a test seam for each risky behavior.
7. Compare a second design when the decision is novel, expensive to reverse, or based on an unproven abstraction.
8. Select the design with the narrowest stable interface and clearest ownership.

Produce:

- example caller usage
- types or schemas
- public signatures
- module ownership map
- invariants and error contract
- test seams
- rejected alternative with one-line reason

Architecture is complete when implementation can proceed without inventing a second source of truth or an unresolved ownership boundary.

For AI-shaped features, explicitly settle the deterministic-vs-LLM boundary, error tolerance, fallback behavior, and 1 to 3 critical-error invariants before specifying prompts or model calls. For larger agentic systems, keep three non-overlapping artifacts (locked intent, one living spec, and locked domain/eval examples) and split headless worker enforcement into three layers: deterministic sensors first, minimal versioned prompts second, and one cold independent review third.

For detailed module vocabulary, use `codebase-design`. For public HTTP or GraphQL contracts, state explicit request/response schemas, versioning, pagination, and error contracts directly.

When the operator explicitly asks for an architecture audit or deepening scan of an existing codebase, follow [architecture audit mode](references/audit.md).
