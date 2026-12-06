---
name: debugging
description: Systematic root-cause debugging - reproduce, isolate, trace, fix, and add a regression test. Use when something fails, a test breaks, an error or stack trace appears, or behavior differs from what is expected.
---

# Debugging

Fix the cause, not the symptom.

## Steps

1. **Capture the failure.** Exact error message, stack trace, inputs, environment, and the expected versus actual behavior. Note what changed recently (`git log`, `git diff`).
2. **Reproduce.** Find the smallest reliable reproduction, ideally a failing automated test. If it cannot be reproduced, say so and gather more evidence before changing code.
3. **Locate.** Follow the stack trace and execution path to the first point where the state is wrong. Read the actual code at each step; do not assume what a function does.
4. **Form hypotheses.** List the plausible causes. For each, name the evidence that would confirm or rule it out.
5. **Test hypotheses.** Use targeted logging, a debugger, assertions, or bisection (`git bisect` for regressions). Change one thing at a time.
6. **Confirm the root cause.** Explain why the bug happens and why it did not happen before. Check whether the same cause affects other code paths.
7. **Fix minimally.** Make the smallest change that removes the cause. Do not suppress the error, add a catch-all, or special-case the failing input.
8. **Add a regression test** that fails before the fix and passes after.
9. **Verify.** Run the regression test, related tests, type check, and lint. Remove temporary logging.

## Report

Root cause, evidence, the fix, the regression test, checks run with results, and any remaining uncertainty or related risk.
