---
name: Testing Standards
description: "Testing principles for Fyllut-Sendinn. Prioritize key flows and extend existing tests before adding new ones."
applyTo: "**/*Test.kt,**/src/test/**/*.kt,**/*.test.ts,**/*.test.tsx,**/*.spec.ts,**/*.spec.tsx"
---

# Testing standards

Check whether the target repository has its own testing skill or testing rules
in `AGENTS.md`. Follow those rules for where and how to write and maintain
tests in that repository.

Language-specific patterns are in `testing-kotlin.instructions.md` and
`testing-typescript.instructions.md`. For Playwright, use
`fyllut-playwright-best-practices` as the primary reference and load
`playwright-testing` when you need introductory Nav examples.

## Test scope

- Prioritize tests that verify key user and data flows at a high level, such as
  API route tests and integration tests.
- Cover pure helper functions and validation logic with unit tests where
  variants or edge cases exist.
- Extend an existing test before you add a new one. When the setup exists, add
  an assertion or test case to that test instead of creating a new test
  function or test file.
- Do not write tests for trivial code without logic, or for behavior that a
  flow test covers.
- Do not add tests to raise line coverage.

## Boundaries

### Always

- Cover new or changed behavior with tests unless existing tests cover it.
- Cover the happy path and failure paths when error handling is part of the
  behavior.
- Use descriptive test names that explain the behavior.
- Clean up test data after each test.
- Run relevant tests before delivery and push. Run broader test suites when
  shared flows or repository rules require them.

### Ask first

Ask the user before you:

- change the test framework or test structure
- add complex fixtures
- modify shared test helpers
- disable or skip tests

### Never

- Do not commit failing tests.
- Do not skip tests without an explicit reason.
- Do not test implementation details.
- Do not share mutable state between tests.
- Do not commit without running the tests.
