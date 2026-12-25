# Implementation Workflow

Use the delivery entry point for authorization and completion criteria.
For a difficult diagnosis, identify the observation that would distinguish
plausible causes. Prefer an existing failing case, log or focused reproduction.
Separate a pre-existing failure site from a newly introduced trigger.
A further probe is useful when it can change the diagnosis or the remedy.

For a change spanning components, trace the affected contract to its consumers,
including failure handling. Keep intermediate behavior safe where changes can
ship separately. Preserve unrelated work and verify the observable outcome.
An implementation idea alone is insufficient evidence for a risky edit.

## Traceback-First Debugging

Traceback beats repository exploration.

For runtime failures:

1. Follow the traceback before searching broadly.
2. Identify the first failing application frame.
3. Validate the inputs and state at the failing line.
4. Form the simplest hypothesis that explains the observed failure.
5. Expand investigation only if the traceback path is insufficient.

Do not start with repository-wide exploration when a stack trace, exception, failing test, or log already identifies a path.

## Scope Control

- Make one logical change at a time.
- Prefer behavior-preserving changes unless the user asks for behavior change.
- Keep refactors local.
- Avoid unrelated cleanup.
- Preserve public contracts unless the task explicitly changes them.
- Preserve user changes in the working tree.

## Exploration Budget

- Start with selected context, stack traces, logs, failing tests, provided files, provided diffs, then named files.
- Expand only to direct callers, callees, tests, schemas, configuration, or CI definitions needed to answer the question or validate the change.
- Stop exploring when the failure, change point, and validation path are known.
- If a bounded pass cannot identify a safe change point, state the missing evidence instead of continuing repository-wide exploration.

## When to Stop

Stop and ask or hand back a decision when:

- The implementation requires an architecture decision not already made.
- The implementation requires a material change to ownership, contracts, data migration strategy, or deployment architecture that was not already authorized or decided. An approved change to these areas calls for stronger impact analysis and validation, not another approval solely because of its category.
- Validation cannot be run and risk is high.
- Further attempts would repeat a failure without new evidence.
- The only available next step is a broad rewrite, new dependency, destructive operation, or public contract change not requested by the user.
- The failure cannot be reproduced and no other trustworthy validation signal exists for a risky behavior change.
- Requirements conflict.

For architecture decisions, state the missing decision instead of continuing delivery work.
