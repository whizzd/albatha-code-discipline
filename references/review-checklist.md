# Code Discipline Checklist

## Before editing

- [ ] Outcome and success check are concrete.
- [ ] Relevant code, callers, data flow, and failure paths were read.
- [ ] Material assumptions and tradeoffs are explicit.
- [ ] Permission boundary is clear.
- [ ] Existing code, standard library, platform, and installed dependencies were checked for reuse.

## While implementing

- [ ] No speculative feature, abstraction, configuration, or dependency was added.
- [ ] Change is surgical and matches existing style.
- [ ] Validation, security, accessibility, error handling, and data-loss protection remain intact.
- [ ] Risky logic has a focused test.
- [ ] Own obsolete imports, helpers, and files were cleaned up.
- [ ] Unrelated defects were noted, not silently changed.

## Before delivery

- [ ] Diff inspected line by line for accidental churn.
- [ ] Reproduction or acceptance check passes.
- [ ] Relevant broader tests pass, or failures are explained with evidence.
- [ ] User-visible output was inspected where applicable.
- [ ] Skipped checks and remaining risks are stated plainly.
- [ ] No partial result is described as complete.
