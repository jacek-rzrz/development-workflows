---
name: test-driven-development
description: >-
  Use when implementing any feature or bugfix, before writing implementation code (3 supporting files)
---

# Test-Driven Development (TDD)

No production code without a failing test first. Write code before the test? Delete it. Start over. Don't keep it as "reference" — delete means delete.

## Language-specific examples

- **Go:** @references/examples-go.md
- **TypeScript:** @references/examples-typescript.md

## Procedure: RED → GREEN → REFACTOR

### 1. RED — Write one failing test

One test. One behavior. Clear name describing the behavior (e.g., `RetriesThreeTimes`, `RejectsEmptyInput`). Prefer real collaborators or in-memory implementations over mocks/stubs.

### 2. Verify RED — Watch it fail

Run the test. Confirm:

- Test **fails** (not errors).
- Failure message matches expectation (feature missing, not typo).
- If test **passes**: you're testing existing behavior — fix the test.
- If test **errors**: fix compilation, re-run until it fails correctly.

### 3. GREEN — Write minimal code to pass

Don't add features, refactor unrelated code, or "improve" beyond the test.

### 4. Verify GREEN — Watch it pass

Run the test. Confirm:

- The new test passes.
- All other tests still pass.
- Output pristine — no errors, no warnings.
- If test **fails**: fix implementation, not test.
- If **other tests fail**: fix now before continuing.

### 5. REFACTOR — Clean up (green only)

Remove duplication, improve names, extract helpers. Keep all tests green. Don't add behavior.

### 6. Repeat

Next failing test for next behavior.

## Gotchas

- Never skip the verify-RED step. If you didn't watch the test fail, you don't know if it tests the right thing.
- "and" in a test name → split into separate tests.
- Hard to test → design problem. Simplify the interface.
- Must mock everything → code too coupled. Use dependency injection.
- Test setup huge → extract helpers. Still complex? Simplify design.

## When adding mocks

Read @references/testing-anti-patterns.md before adding mocks or test utilities.

## Verification Checklist

Before marking work complete:

1. [ ] Every new behavior has a test (extracted helpers from REFACTOR step don't need their own tests)
2. [ ] Watched each test fail before implementing
3. [ ] Each test failed for expected reason (feature missing, not typo)
4. [ ] Wrote minimal code to pass each test
5. [ ] All tests pass
6. [ ] Output pristine (no errors, warnings)
7. [ ] Tests use real collaborators or in-memory implementations (mocks/stubs only when no practical alternative)
8. [ ] Edge cases and error paths covered
