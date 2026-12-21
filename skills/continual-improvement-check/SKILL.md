---
name: continual-improvement-check
description: "Use when planning or developing an AI or agent workflow that will handle repeated real tasks. Ask whether its outcomes could improve later versions."
---

# Continual improvement check

For an AI or agent workflow that will handle repeated real tasks, ask:

> Could representative real outcomes from this system become evaluated improvements to later versions?

Record a one-sentence answer in the plan. If yes, name one outcome signal worth keeping and one quality check that could judge it. Stop there unless the user asks to design the improvement loop.

When designing or running that loop:

- Cluster recurring failure and rejection modes before patching prompts or rules so fixes target the top recurring class instead of overfitting to the last failed run.
- Route human-vs-judge disagreements into an unfrozen validation inbox while keeping holdout splits strictly frozen for paired A/B checks, and enforce a false-approval specificity floor alongside agreement.

Done when the plan contains a direct answer.

Inspired by Shopify Engineering's Sidekick continual-learning loop: https://shopify.engineering/sidekicks-continual-learning-loop
