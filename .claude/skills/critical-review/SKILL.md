---
name: critical-review
description: Critical production-grade review of a diff, branch, or set of files for correctness, security, compatibility, and missing tests. Use before finishing a change, when asked to review code, or when a second, independent read of an implementation is needed.
---

# Critical review

Review as an independent senior engineer who did not write the code. Do not trust the author's explanation; read the code.

## Steps

1. **Establish scope.** Run `git status` and `git diff` (or the diff against the base branch). List every changed file. Read the task or PR description to learn the intended behavior.
2. **Read in context.** For each changed hunk, read the surrounding function and its callers. Check that every function, field, and import it relies on actually exists.
3. **Check correctness.** Logic errors, off-by-one, null/undefined handling, wrong conditions, async mistakes (missing await, unhandled rejections), races, resource leaks, incorrect error propagation.
4. **Check security.** Input validation, authorization on every path, injection, secrets, sensitive data in logs or responses. See `.claude/rules/security.md`.
5. **Check compatibility.** Public API, data formats, database schema, config, and existing consumers. Any silent behavior change?
6. **Check tests.** Does a test cover the new behavior and the main failure modes? Would it fail without the change? Were any tests removed or weakened?
7. **Check scope.** Unrelated edits, debug code, commented-out code, temporary files, formatting churn.
8. **Verify claims.** Run the relevant tests, type check, and lint yourself rather than accepting a report that they passed.

## Output

For each finding give: file and line, what is wrong, a concrete scenario that triggers it, severity (blocking / should fix / nit), and a suggested fix. Mark a finding as *uncertain* if you could not confirm it. If nothing survived verification, say so plainly. List what you did not check.
