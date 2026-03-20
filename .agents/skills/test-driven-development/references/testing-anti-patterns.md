# Testing Anti-Patterns

**Load this reference when:** adding mocks, writing test utilities, or tempted to add test-only methods to production code.

Test what the code does, not what the mocks do. Mocks isolate — they are not the thing being tested.

For language-specific examples of each anti-pattern, see @references/examples-go.md or @references/examples-typescript.md.

## Anti-Pattern 1: Testing Mock Behavior

Asserting that a mock was called or that a mock element exists tells you nothing about real behavior. Test the actual outcome through the public API instead.

**Before asserting on any mock:** ask "Am I testing real behavior or mock existence?" If mock existence — delete the assertion and test real behavior.

## Anti-Pattern 2: Test-Only Methods in Production

Adding methods to production types that are only called from tests pollutes the production API and is dangerous if accidentally invoked in production.

**Before adding any method to a production type:** ask "Is this only used by tests?" If yes — put it in a test helper instead.

## Anti-Pattern 3: Mocking Without Understanding Dependencies

Mocking a dependency that has side effects your test depends on will silently break the test. Over-mocking "to be safe" hides real behavior.

**Before mocking any dependency:**
1. What side effects does the real implementation have?
2. Does this test depend on any of those side effects?
3. If yes — mock at a lower level or use an in-memory implementation that preserves the behavior.

## Anti-Pattern 4: Incomplete Test Doubles

Partial test doubles only include fields you know about. Downstream code may depend on fields you omitted, causing silent failures.

Mock the COMPLETE data structure. Partial mocks fail silently when code depends on omitted fields.

## When Mocks Become Too Complex

Warning signs:
- Mock setup longer than test logic
- Mocking everything to make test pass
- Test breaks when mock changes

When this happens: use integration tests with real components. They are often simpler than complex mocks.

## Quick Reference

| Anti-Pattern                    | Fix                                              |
| ------------------------------- | ------------------------------------------------ |
| Assert on mock state            | Test real behavior through public API             |
| Test-only methods in production | Move to test helpers                              |
| Mock without understanding      | Understand dependencies first, mock minimally     |
| Incomplete test doubles         | Mirror real data structures completely            |
| Over-complex mocks              | Use in-memory implementations or integration tests |

## Red Flags

- Methods only called in test files
- Mock setup is >50% of test
- Test fails when you remove mock
- Can't explain why mock is needed
- Mocking "just to be safe"
