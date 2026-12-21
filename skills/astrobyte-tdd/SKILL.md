---
name: astrobyte-tdd
description: Pragmatic red-green-refactor for behavior changes and bug fixes when a test seam is clear and cheap. Use when asked for TDD, a regression test, or test-first work.
---

# Astrobyte TDD

## Choose the seam

Describe one observable behavior and choose the cheapest test that fails for the right reason.

Use TDD when the seam is deterministic and the loop is tight. For expensive training, hardware-specific runtimes, broad end-to-end systems, or unclear failures, first build a smaller reproduction, contract test, smoke check, or measurement harness. State why a red unit test is not trustworthy before using another proof.

## Red

1. Write one test for the requested behavior. Assert public behavior.
2. Run it and observe the expected failure.
3. Fix the test or seam if it fails for setup, syntax, or an unrelated cause.

Red is complete when the failure specifically demonstrates the missing behavior or bug.

## Green

1. Implement the smallest change that can satisfy the test.
2. Run the focused test.
3. Run affected regression coverage after it passes.

Green is complete when the new test and affected tests pass without skips or weakened assertions.

## Refactor

Improve names, duplication, boundaries, and data shapes while keeping the loop green. Stop when the code is direct and the abstraction level matches existing needs.

For empirical ML quality, keep code tests separate from experiment acceptance. A green training test proves the pipeline works; evaluation data proves the model improved.

## Placement and scope

- **Own the domain suite:** add regression tests to the module's domain test suite instead of creating chronological `test_phaseN_*`, `Round2*`, or duplicate trophy files.
- **Size to the threshold:** build synthetic datasets just above the boundary under test (for example `threshold + 5`, not `150x`) and match adversarial inputs to the repository's real threat model.
- **Test behavior, not implementation:** every permanent test should fail when observable behavior breaks and keep passing when internals are refactored. When trimming slow tests, preserve the observable property rather than weakening assertions to timing or mocks.
- **Separate proof from permanent CI:** ephemeral proof (a repro command or throwaway test deleted before commit) is valid proof for narrow fixes when a permanent test would be redundant or low value.

## Anti-patterns

- **Mock drift:** a boundary mock returns, raises, or writes behavior the real dependency never would, so tests pass against behavior that does not exist. Derive boundary mocks from an independent source of truth (recorded response, docs/schemas/types, or contract test).
