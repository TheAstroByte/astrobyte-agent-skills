---
name: to-spec
description: Synthesize the current conversation and codebase context into a seam-first spec for a local file or the configured issue tracker, without an interview.
disable-model-invocation: true
metadata:
  opencode/autoinvoke: "false"
---

This skill takes the current conversation context and codebase understanding and produces a spec. Do not interview the user; synthesize what is already settled.

## Process

1. Explore the repo to understand the current state of the codebase if you have not already. Use the project's domain glossary (`GLOSSARY.md`) throughout the spec and respect ADRs in `docs/adr/` for the touched area.

2. Sketch the seams at which to test the feature. Prefer existing seams over new ones and use the highest seam possible. Fewer seams across the codebase are better (ideally one). Confirm the proposed seams with the user.

3. Write the spec using the template below. Ask where to write it if no destination is already agreed (a local Markdown path or the repository's configured issue tracker), and confirm before publishing to an external tracker.

<spec-template>

## Problem Statement

The problem the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A numbered list of user stories covering the feature:

1. As an <actor>, I want <feature>, so that <benefit>

## Implementation Decisions

Decisions already made:

- Modules built or modified and their interfaces
- Technical clarifications and architectural decisions
- Schema changes, API contracts, and key interactions

Avoid brittle file paths or full code snippets. Exception: when a prototype produced a snippet that encodes a decision more precisely than prose (state machine, reducer, schema, type shape), inline the decision-rich excerpt and note it came from a prototype.

## Testing Decisions

- What makes a good test (external behavior at the chosen seam, not implementation details)
- Which modules are tested and prior art for similar tests in the codebase

## Out of Scope

What is explicitly excluded from this spec.

## Further Notes

Any remaining context or constraints.

</spec-template>
