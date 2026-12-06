# Testing standards

## Approach

- Define expected behavior before implementing. Where practical, write a failing test first, then make it pass.
- For bug fixes, add a regression test that fails without the fix and passes with it.
- Test behavior through public interfaces, not implementation details.
- Cover the relevant edge cases (see the edge-case table in `CLAUDE.md`), not only the happy path.
- Keep tests deterministic: no reliance on wall-clock time, random values, network, or test order without control.

## Rules

- Never delete, skip, or loosen a test because it exposes a bug. Fix the bug, or report it.
- Never change an assertion to match new output without confirming the new output is correct.
- Never mock the thing under test. Mock only external boundaries you do not control.
- Never point tests at production data or services.
- Use the project's existing test framework, helpers, fixtures, and naming conventions.

## Running checks

- Run the focused tests first, then the broader suite affected by the change.
- Also run type checking, linting, and the build where the project has them.
- Read the actual output. Report the exact command and result; distinguish failures you caused from failures that existed before your change (verify by running on the unchanged code when in doubt).
