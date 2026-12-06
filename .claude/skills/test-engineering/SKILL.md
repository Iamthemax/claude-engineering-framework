---
name: test-engineering
description: Design and write meaningful tests - behavior first, edge cases, regression coverage - using the project's existing framework. Use when adding tests, defining expected behavior before implementing, or assessing whether a change is adequately tested.
---

# Test engineering

## Steps

1. **Learn the setup.** Find the test framework, runner command, directory layout, fixtures, factories, and mocking conventions already in the project. Use them; do not add a new framework.
2. **Define behavior.** Write down the expected behavior as concrete cases: inputs, preconditions, and expected outputs or side effects.
3. **Choose cases.** Happy path, boundaries, empty/null/missing input, invalid input, error paths, permissions, concurrency or retries where relevant, and known past bugs. Use the edge-case table in `CLAUDE.md`; pick what the risk justifies.
4. **Pick the level.** Unit tests for pure logic, integration tests for boundaries (database, HTTP, queues), end-to-end only for critical user flows.
5. **Write tests that can fail.** Assert on observable behavior. Each test should fail if the behavior breaks; confirm this for new regression tests by running them against the unfixed code.
6. **Keep them reliable.** Control time, randomness, and external services. No order dependence. No production data.
7. **Run and read.** Run the new tests and the surrounding suite. Report the exact commands and results.

## Rules

- Never weaken, skip, or delete a test to make the suite pass.
- Never update an expected value without confirming the new value is correct.
- Mock only boundaries you do not own; never mock the unit under test.
