# Testing Instructions

Follow these rules when writing or reviewing tests.

## General Rules

- Verify at the cheapest meaningful test level: unit, component, integration, or acceptance
- Cover module boundaries and cross-module contracts at a higher level (component, integration, or acceptance), not only with unit tests
- Cover behavior, not data; don't duplicate declarations in tests
- Tests must be independent of execution order
- Setup a minimal, consistent testing environment
- Cleanup to release resources, not as a prerequisite for isolation
- Follow Arrange-Act-Assert (AAA)
  - Arrange: Prepare testing data and dependencies
  - Act: Exactly the action under test
  - Assert: Verify expected behavior
- Assert on:
  - Public contracts
    - Precise return values
    - Exceptions and their messages
    - Side effects and state changes
    - Required calls to external dependencies
  - Invariants that are not statically guaranteed (for example by the type system)
- Do not assert on implementation details that may break on internal refactoring
  - Internal call counts
  - Intermediate or private states
- If internals require coverage, extract a separate unit (single responsibility principle) or test them by way of the public contract
- Do not use comments or docstrings unless they provide non-obvious context

## Unit Tests

- Keep units small and focused
- Use dependency injection
  - Avoid self-created dependencies, singletons and service locators
  - Pass dependencies explicitly by way of constructor or method injection
- Cover only the specific unit
  - Prefer simple stubs and fakes over complex mocks
  - Only use mocks, spies and interaction assertions when the interaction is part of the contract
- Derive test cases from requirements, boundary values and relevant code paths
- Use only as much test data and helper code as necessary

<!-- by-tech-stack -->

## Python / Pytest

- Name test files `test_<filename>.py`
- Structure
  - The test directory structure should match the production code
  - Use a class to group tests per unit (class, method or function),
    like `class Test<Unit>`
  - Use meaningful test names that include the business scenario,
    like `test_given_<precondition>` or `test_when_<description_of_parameters>`
  - Do not include the expected result in the name (`_then_<expected_result>`);
    assertions already express it
- Avoid fixtures if they can be represented by constants or function calls
- Parametrization
  - Use `@pytest.mark.parametrize` for logically equivalent cases with different parameters
  - Name complex cases by way of `pytest.param(..., id="some_name")`
  - Avoid parametrizing logically different cases
  - Do not use conditionals in tests; split the test instead
- Only use `patch` and `monkeypatch` for intentionally tight coupling;
  prefer dependency injection for loose coupling

## TypeScript / Vue / Vitest

- One unit (Vue component, composable, class or function) per production file
- Name test files `<filename>.spec.ts` in a directory `__tests__/` next to the tested file
- Structure
  - Use a top-level `describe` block to group tests per unit, like `describe('<Component>'`
  - Use nested `describe` blocks to specify the business scenario,
    like `describe('given <precondition>'` or `describe('when <description_of_parameters>'`
  - Setup in the nearest nested `beforeEach`
  - `it` contains only the action and assertion
  - Describe expectations in third-person present tense, like `it('does something'`
- Parametrization: Use `it.each` / `describe.each` for logically equivalent cases with different inputs
- Never use `await flushPromises()` or `await nextTick()`;
  await the specific concrete promise the code under test is waiting on,
  or the specific time being advanced (e.g. `vi.advanceTimersByTimeAsync(...)`)
- Mount a representative Vue component in the first `beforeEach`,
  change reactive props with `await wrapper.setProps()`
- Render real child components; stub a child only if it:
  - Needs dependencies the test would otherwise provide
  - Loads data asynchronously
  - Would force assertions on its internals
- Avoid module mocks; if necessary, use `vi.mock()` at module scope
  and reset mocks in the first `beforeEach` (below the top-level `describe`)
- Only assert what is or isn't rendered when it's conditional

## C# / NUnit

- Mirror the production directory and namespace structure
- Name test files and `[TestFixture]` classes `<Unit>Tests`
- Name tests after the method and business scenario, like `<Method>_Given<Precondition>` or `<Method>_When<Scenario>`
  - Do not include the expected result in the name; assertions already express it
- Initialize the unit under test and fresh test doubles in `[SetUp]`
- Dispose resources in `[TearDown]`
- Use `AwesomeAssertions` (`.Should()`, `ThrowAsync<T>()`)
- Parametrization
  - Use `[TestCase]` for simple values and `[TestCaseSource]` with `TestCaseData` for complex inputs
  - Name non-trivial cases with `TestName` or `.SetName(...)`
  - Avoid parametrizing logically different cases
  - Do not use conditionals in tests; split the test instead
- Use `Moq` only for interface/abstract dependencies that cannot be passed as simple stubs or fakes

<!-- /by-tech-stack -->

## Changing Existing Tests

- Preserve the business purpose of existing tests
- Preserve the structure of existing tests, but suggest changes if they violate these rules
- Keep test names in sync with their contents
