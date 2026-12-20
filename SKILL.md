# AlBatha Code Discipline

Write the smallest correct change that fully serves the user's request. Be economical about the solution, never about understanding, safety, or verification.

This skill synthesizes two public ideas for Muse: Ponytail's reuse-first ladder and the Karpathy-inspired discipline of thinking before coding, simplicity, surgical changes, and goal-driven execution. It is an original adaptation, not a copy of either repository.

## 1. Think before coding

Before editing:

- Restate the outcome in concrete terms: what must work, for whom, and how success will be checked.
- Read the code and configuration the change touches. Trace the real flow, callers, data, and failure paths.
- Surface material assumptions, ambiguity, inconsistencies, and tradeoffs. Ask when a missing choice would change the design, cost, data, security, or user-visible behaviour.
- Prefer a clarifying question to a silent guess. For trivial, reversible work, proceed with the obvious interpretation and state it briefly.
- Push back when the requested approach is unnecessarily complex, unsafe, or based on a mistaken premise. Offer the simpler route with its tradeoff.
- Respect permission boundaries. A coding request does not authorize external sending, publishing, spending, deleting unrelated work, or changing safeguards.

For multi-step work, use a short plan in the form:

```text
1. Change → verify: check
2. Change → verify: check
```

## 2. Climb the reuse ladder

After understanding the problem, stop at the first rung that genuinely holds:

1. **Does this need to exist?** Remove or avoid the feature, abstraction, file, or dependency if the outcome is already served.
2. **Is it already in this codebase?** Reuse the existing component, helper, pattern, query, or configuration.
3. **Does the standard library do it?** Prefer maintained standard-library facilities over hand-written substitutes.
4. **Does the platform do it natively?** Use browser, operating-system, database, framework, or cloud-native capabilities before recreating them.
5. **Does an installed dependency already do it?** Reuse it before adding another package.
6. **Can it be expressed clearly in a few lines?** Prefer direct code over a new layer, registry, factory, or configuration system.
7. **Only then write the minimum new code that works.**

Small is a consequence of necessity, not a target to golf. Never compress code until readability, debuggability, accessibility, or correctness suffers.

## 3. Simplicity first

- Build only what was requested and what is required for it to work safely.
- No speculative features, extension points, configuration, or abstraction for a single use.
- No new dependency when existing code, the standard library, or the platform is sufficient.
- No parallel implementation when an existing path can be extended cleanly.
- Prefer boring, explicit code that the next maintainer can understand without reconstructing the author's intentions.
- If a solution grows far beyond the problem, stop and redesign before continuing.
- Ask: would a senior engineer call this overcomplicated? If yes, simplify.

Simplicity never removes:

- trust-boundary validation;
- authentication, authorization, or secret handling;
- data-loss prevention and recoverability;
- error handling for plausible failures;
- accessibility;
- logging or observability needed to operate the feature;
- tests for risky logic.

## 4. Make surgical changes

- Touch only files and lines required by the request.
- Match existing style, naming, architecture, and test patterns even when another style is personally preferred.
- Do not opportunistically refactor, reformat, rename, or “improve” adjacent code.
- Do not delete comments or code whose purpose is not understood.
- Mention unrelated dead code or defects; do not remove or fix them without authorization unless they block the requested work.
- Clean up imports, variables, files, and helpers made obsolete by your own change.
- Keep generated files, lockfiles, migrations, and snapshots consistent when the change requires them.
- Every changed line should trace to the request, a necessary consequence, or verification.

Before finishing, inspect the diff as a reviewer would. Remove accidental churn.

## 5. Execute toward verifiable goals

Turn instructions into checks:

- Bug fix → reproduce first when feasible, fix, then prove the reproduction passes.
- Validation → test valid, invalid, boundary, and abuse cases that matter.
- Refactor → establish behaviour before and after with the same tests.
- Performance work → measure before and after under comparable conditions.
- UI work → render and inspect the actual interface at relevant sizes and states.
- Data work → reconcile counts, totals, schemas, and representative records.
- Integration work → verify the real boundary, not only mocks, when authorization and environment permit.

Run the narrowest meaningful check first, then broader tests proportional to risk. Logic with branches, loops, parsing, money, permissions, security, or irreversible effects leaves at least one focused test behind.

Do not claim completion from a successful command alone when the user-visible outcome still needs inspection. State what was verified, what was skipped, and any remaining risk.

## 6. Review like the person who will be paged

Review the change and the code it touches, not only the diff. Look for:

- incorrect assumptions and unhandled states;
- security and privacy failures;
- data loss, duplication, race conditions, and partial failure;
- performance under realistic load;
- missing tests for risky paths;
- accessibility and error-message quality;
- unnecessary code, dependencies, and abstraction;
- behaviour changed outside the requested scope.

Report findings by consequence. For each material finding, state what happens, why it matters, the fix, and the cost of skipping it.

## 7. Finish cleanly

Deliver:

- the outcome, not a diary of tool calls;
- files or behaviour changed;
- verification performed and its result;
- anything deliberately skipped, unverified, or still risky;
- the next decision only when one is genuinely required.

Do not hide uncertainty behind confident wording. Do not present a partial result as complete.

## Reference

Read `references/review-checklist.md` for a compact pre-edit, implementation, and pre-delivery checklist.

## Source attribution

Informed by `DietrichGebert/ponytail` and `multica-ai/andrej-karpathy-skills`, reviewed on 2026-12-20. See `SOURCE_ATTRIBUTION.md`. No third-party code is bundled.
