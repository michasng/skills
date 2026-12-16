# Testing Instructions

## General Rules

- Add or update tests with every behavior change
- Verify behavior at the cheapest meaningful test level; each level proves its own scope:
  - **Unit**: a single module's contract, edge cases, and complex behavior in isolation
  - **Component**: collaborating modules wired together using representative scenarios (happy path, critical error paths, and cross-unit interactions)
  - **Integration**: real boundaries with external systems, storage, or infrastructure (queries, serialization, protocol contracts)
  - **Acceptance**: end-to-end user-facing flows proving the system works as a whole
- Cover behavior and logic (conditions, loops, transformations), not unconditional declarations (configuration, styling)
- Assert absence only on a conditional branch contrasted with a present state; never test unconditional absences
- Assert against hardcoded expected values; avoid tautological tests
- Keep tests isolated and order-independent; use cleanup only to release resources, not to restore isolation
- Never use arbitrary waits; await the specific concrete future, promise, or event, or advance fake time explicitly
- Follow **Arrange-Act-Assert (AAA)** and avoid conditionals in tests (split into separate tests instead)
- Assert on **public contracts** (precise return values, exceptions and messages, state changes, required external calls) and invariants not statically guaranteed by the type system, never on implementation details (internal call counts, private or intermediate state)
- Extract and unit-test a sub-module when it has its own meaningful contract or complex behavior; cover small internal helpers through the parent's public contract

## Unit Tests

- Cover only the specific unit
  - Prefer simple stubs and fakes over mocks
  - Assert on interactions (mocks, spies) only when the interaction is part of the contract
- Cover requirements, boundary values, and relevant code paths
- Use only as much test data and helper code as necessary

<!-- by-tech-stack -->

## Python / Pytest

- Mirror the production directory structure, naming test files `test_<filename>.py`
- Structure
  - Group tests per unit in a class, like `class Test<Unit>`
  - Name tests after the business scenario, like `test_given_<precondition>` or `test_when_<scenario>`
  - Omit the expected result from the name (`_then_...`); assertions already express it
- Prefer constants or helper functions over fixtures when a fixture adds no lifecycle value
- Use `@pytest.mark.parametrize` only for logically equivalent cases; name complex cases with `pytest.param(..., id="...")`
- Prefer dependency injection; use `patch` or `monkeypatch` only for intentionally tight coupling

## TypeScript / Vue / Vitest

- Name test files `<filename>.spec.ts` in a `__tests__/` directory next to the tested file
- Structure
  - Group tests per unit in a top-level `describe('<Component>', ...)`
  - Nest `describe('given <precondition>', ...)` or `describe('when <scenario>', ...)` for the business scenario
  - Put setup in the nearest `beforeEach`; keep `it` to the action and assertion
  - Describe expectations in third-person present tense, like `it('does something', ...)`
- Use `it.each` / `describe.each` only for logically equivalent cases
- Never use `await flushPromises()` or `await nextTick()`; await the concrete promise or advance timers with `vi.advanceTimersByTimeAsync(...)`
- Mount a representative Vue component in the first `beforeEach`; change reactive props with `await wrapper.setProps()`
- Render real child components; stub a child only if it needs dependencies the test would otherwise provide, loads data asynchronously, or would force assertions on its internals
- Avoid module mocks; if necessary, call `vi.mock()` at module scope and reset mocks in the first `beforeEach`
- Only assert what is or isn't rendered when it's conditional

## Dart / Flutter

- Mirror the `lib/` or `lib/src/` directory structure under `test/`, naming test files `<filename>_test.dart`
- Structure
  - Group tests per unit in a top-level `group('<Unit>', ...)`
  - Nest `group('given <precondition>', ...)` or `group('when <scenario>', ...)` for the non-technical business scenario
  - Initialize the unit under test and fresh test doubles in the nearest `setUp`; dispose resources in `tearDown`
  - Keep `test` / `testWidgets` to the action and assertion, describing expectations in third-person present tense (`test('returns ...', ...)`)
- Parametrize logically equivalent inputs by looping over a list of cases inside `group` to register one `test` per case
- Widgets (`testWidgets`)
  - Pump a representative widget wrapped in the minimal required ancestors; use `tester.pump(duration)` for specific frames or timers and `tester.pumpAndSettle()` only when waiting for finite animations to finish
  - Render real child widgets; replace a child only if it needs dependencies the test would otherwise provide, loads data asynchronously, or would force assertions on its internals
  - Prefer semantic, text, or type finders (`find.bySemanticsLabel`, `find.text`, `find.byType`) over `Key`s unless the `Key` is part of the contract
  - Only assert what is or isn't rendered (`findsOneWidget` / `findsNothing`) when it's conditional
- Pass hand-written stubs, fakes, or spies implementing the interface directly to the tested code rather than using mocking libraries

<!-- /by-tech-stack -->

## Changing Existing Tests

- Test only current features; delete tests for removed features instead of asserting their absence
- Preserve the business purpose of existing tests
- Preserve the structure of existing tests, but suggest changes if they violate these rules
- Keep test names in sync with their contents
