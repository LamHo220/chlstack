---
name: code-tdd
description: Use when implementing any feature, bugfix, refactoring, or behavior change, before writing production code.
---

# Test-Driven Development (TDD)

## Iron Law

**No production code without a failing test first.**

- Applies to new features, bug fixes (always reproduce with a failing test first), refactors, and behavior changes.
- Only skip for throwaway prototypes, generated code, or config files—and only with explicit user permission.
- Wrote production code before the test? Delete it and reimplement from the test. Do not keep it as reference or adapt it.
- Treat "too simple", "I'll test after", "already manually tested", and "sunk cost" as invalid rationalizations.

## Cycle

1. **RED**: Write one minimal test for one observable behavior. Run it and verify it fails *because the behavior is missing* (not a syntax/import/setup error, and not already passing).
2. **GREEN**: Write the minimal production code to pass that test—no speculative options or unrelated changes. Re-run and verify it passes cleanly without errors or warnings.
3. **REFACTOR**: Clean up duplication and naming only while green, without adding behavior.
4. **FULL SUITE**: Before reporting done, run the project's full test suite (not just your new file). Report every failing test by name—including pre-existing ones. Never omit a red test.

## Honest Tests

- **Name the break**: Before writing assertions, identify the production bug that would make the test fail. Do not test framework mechanics, trivial forwarding/constants, or human prose.
- **Independent expectations**: Use hand-derived literals or table-driven fixtures—never compute expected values with the code under test or its helpers.
- **Behavior, not text**: Assert observable outputs, side effects, exit codes, and boundary contracts—not private structure, constant values, or grepped source lines.
- **Real code over mocks**: Mock only slow or external boundaries, and inspect the real method's side effects first so mocks don't swallow state the test relies on.
  - Never assert on mock existence; mirror complete real response shapes (all documented fields).
  - Assert contract-critical args, call counts, and ordering; use distinct fixtures per branch (success, error, malformed).
  - When mock setup outweighs test logic, switch to an integration test with real components.
- **No test-only production APIs**: Put test helpers and cleanup in test utilities, never on production classes.
- **Mutation check**: Before finishing, mentally mutate the production code (wrong branch, wrong arg/constant, missing side effect, default return, missing edge-case guard). Every realistic break should fail at least one test.
