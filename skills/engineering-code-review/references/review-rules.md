# Review Rules

Use these rules when the core contract needs deeper finding, evidence, or risk guidance.

## Evidence Hierarchy

Requirements evidence is contextual, in this order:

1. Explicit user review objective.
2. Accepted repository specs, ADRs, and linked issue acceptance criteria.
3. MR/PR description.
4. Commit messages and branch names as weak clues.
5. Tests and existing code as behavior evidence, not automatic product requirements.

Missing formal requirements do not block ordinary correctness review. Mark requirements coverage as unverified when needed. If sources conflict and authority is unclear, expose the conflict rather than choosing one silently.

When an applicable primary criterion and a derived design or ADR are available, distinguish what the criterion requires, how the design interprets it, and what reachable code and tests actually do. Green design-derived tests cannot settle a conflict with an unambiguous accepted criterion. For example, rejecting every result in a batch contradicts an explicit requirement to retain valid items even if the design and tests expect all-or-nothing behavior. Report the narrow mismatch; ask about disputed source authority or unspecified cases rather than inventing policy.

Repository standards, in this order:

1. Repository instructions and documented contracts.
2. Compiler, typechecker, formatter, linter, and policy tools.
3. Language and framework guarantees.
4. Risk-based maintainability heuristics.

Project rules override generic preferences. Do not repeat findings already reliably enforced by tooling. Naming preferences and code smells are not defects without a concrete risk.

## Risk Calibration

Use the core Basic / Production / Critical depth profiles as internal review calibration, not output quotas or a replacement for the finding model. Prefer evidence from actual callers, accepted contracts, tests, deployment configuration and known workload over generic best practices. Distinguish current operation from explicitly committed future requirements; do not invent numeric thresholds. Escalate only the affected scope. If material guarantees are uncertain, make a bounded check or state the uncertainty rather than inventing a defect.

For repeat execution, trace the same logical operation through its caller, delivery semantics, retry/timeout behavior and effect boundary. Determine whether a duplicate effect is harmful under the accepted contract, whether existing transactions, unique constraints, conditional writes, or naturally idempotent behavior already protect it, and whether the remedy is proportionate. Do not confuse concurrent requests for distinct logical operations with duplicate delivery. Apply the same trigger/consequence/remedy test to other reliability and scalability concerns.

Examples (illustrative, not task evidence):

- A personal bot returns a read-only catalog result; repeated reads are harmless and no resource issue is demonstrated. Do not require deduplication, distributed locks or new infrastructure.
- An ordinary CRUD service atomically sets a field without other effects. A retry is acceptable under an explicit last-applied-write-wins contract that allows delayed retries to overwrite intervening writes. Atomicity alone does not establish this contract: A succeeds but loses its response, B writes a new value, then retry A overwrites B. If accepted behavior forbids that, review the ordering violation and consider an existing row version/conditional write using the original version across retries; do not require a separate key store. Review downstream effects independently.
- A worker consumes messages from an at-least-once queue and increments a durable balance. Duplicate delivery can repeat the mutation; examine atomicity and durable deduplication at the effect boundary even at low traffic. A unique constraint or existing transactional mechanism may suffice.
- A payment operation may be retried after an ambiguous response. Even for a single user, verify required protection against duplicate charges and the provider's idempotency/reconciliation contract; do not assume a local lock resolves a remote ambiguous outcome.

## Risk Lenses

Use only relevant lenses, but inspect them independently before deduplication. Integration and simplicity are part of every general review, including Basic; narrow user-requested reviews stay within their stated focus:

- Requirements and scope: the change implements the accepted behavior and does not silently broaden it.
- Correctness and regression: changed control flow, edge cases, defaults, state transitions, serialization, and failure behavior.
- Data and concurrency: integrity, transactions, retries, idempotency, ordering, locking, races, and partial failure.
- Reliability: timeouts, cancellation, cleanup, resource ownership, error propagation, and recovery.
- Security and privacy: trust boundaries, authorization, validation, injection, sensitive data, logging, and audience.
- Compatibility: public APIs, schemas, migrations, protocols, configuration, feature flags, and downgrade/coexistence behavior.
- Performance and resources: only when reachability and workload make the risk material.
- Tests and CI: whether evidence executes the changed behavior and belongs to the pinned snapshot.
- Repository standards: documented contracts and tool-backed requirements.
- Integration and simplicity: existing extension points, state and responsibility ownership, parallel paths, dependencies, and avoidable maintenance cost in the changed behavior.
- Maintainability: only concrete delivery impact, likely misuse, or costly local complexity.

Aggregate findings into one report. A defect found through several lenses remains one root-cause finding.

## Integration and Simplicity

Trace changed behavior through its direct callers, dependencies, contracts, and state owners before judging structure. Compare the implementation with an existing extension point or a smaller local option only where the supplied evidence supports that comparison.

Inspect relevant choices:

- added layers, dependencies, classes, wrappers, interfaces or generic mechanisms and the requirement they serve;
- duplicated standard-library, framework or repository capabilities;
- configuration, extensibility, defensive branches, retries, locking, caching or deduplication justified only by hypothetical future needs;
- unnecessary test, deployment, debugging or operational burden introduced by the implementation;
- duplicate sources of truth, split state ownership, and synchronization obligations;
- a parallel implementation path that must stay aligned with existing behavior;
- special cases, wrappers, or generic mechanisms that obscure responsibilities or make later changes error-prone;
- test seams and compatibility adapters, including the constraints that justify them.

Accepted design rationale is evidence to check against requirements and reachable behavior. A seam with one current caller can still protect a required boundary. File count, abstraction count, unfamiliar style, and preference for another equivalent approach do not establish a defect.

For each simplification finding, establish:

1. The exact location and concrete complexity or maintenance consequence.
2. A viable smaller option and how it fits the existing behavior or extension point.
3. The accepted requirements, responsibility boundaries, and compatibility that option preserves.
4. The expected benefit, change cost, and regression or migration risk; defer changes whose benefit does not justify that cost.
5. Evidence-based severity and disposition: a useful optional improvement stays non-blocking; complexity is blocking only if its demonstrated consequence makes the change unsafe to merge (for example, inconsistent state or a broken contract). Style preference never makes it blocking.

Recommend the smallest remedy that addresses the demonstrated consequence. Do not invent requirements, remove justified seams, or reopen settled constraints merely to reduce code. Escalate a broader unresolved design decision under Architecture Concerns below only when it materially affects this change.

No finding is required for any lens. A clean result with honest coverage is preferable to speculative defects or an unsupported simplification proposal.

## Finding Record

Record:

```text
title
review lens
severity: critical | high | medium | low
disposition: blocking | non-blocking
confidence: high | medium | low
current location
immutable evidence provenance
problem and root cause
trigger or reproducer
observable impact
minimal fix direction
validation status
change attribution
discussion status
```

One finding covers one root cause, not a bundle of symptoms. Locations must identify the current pinned revision, not only a mutable branch line number.

## Severity, Disposition, and Confidence

Severity is impact plus reachability:

- `critical`: realistic compromise, irreversible data loss, broad outage, or similarly catastrophic impact.
- `high`: substantial core-behavior, security, data-integrity, public-contract, or compatibility failure.
- `medium`: confirmed limited-impact or uncommon failure, possibly with a workaround.
- `low`: small but concrete issue without serious delivery risk.

Disposition is independent:

- `blocking`: the change should not merge safely until resolved.
- `non-blocking`: useful and concrete, but safe merge does not depend on it.

Confidence is independent:

- High-confidence issues may be confirmed findings.
- Medium-confidence uncertainty may be a concrete question when the answer affects merge safety.
- Low-confidence speculation is suppressed.
- Blocking disposition normally requires high confidence.
- High potential impact with insufficient evidence becomes a question or `Blocked by missing evidence`, not an inflated defect.

## Change Attribution

Exclude unrelated pre-existing defects. Include a pre-existing issue only when the reviewed change:

- exposes it to a new reachable path;
- worsens its impact or frequency;
- depends on its broken assumption;
- claims to fix it but does not; or
- cannot safely merge without addressing it.

State this attribution explicitly when it is not obvious. An unchanged failure site can be newly reachable because a change supplies different inputs. When safe and useful, compare baseline and changed paths under the same inputs and controlled dependency responses, then explain both the old failure-handling gap and the new trigger.

## Test Findings

Do not demand tests mechanically. Raise a missing or weak-test finding only for a specific risk, such as:

- regression for a fixed bug;
- new behavior or error path;
- public API or serialized contract;
- security boundary;
- schema or migration behavior;
- retry, timeout, concurrency, ordering, or idempotency behavior;
- a test that appears relevant but does not execute the changed path.

Distinguish a concrete test defect from a general validation gap.

## Non-blocking Improvements

Include only high-value, local, actionable improvements tied to:

- concrete complexity that makes the changed behavior error-prone;
- meaningful duplication;
- brittle tests;
- misleading contracts;
- likely misuse.

Exclude taste, naming preferences without impact, equivalent alternatives, speculative abstractions, broad refactors, and tool-enforced trivia.

## Architecture Concerns

Describe the concrete change-level risk first. A broad service-boundary, migration, target-architecture, or readiness decision belongs to `engineering-architecture`.

Report a blocking design question only when the concrete change genuinely cannot merge safely without that decision. Do not turn the review into a repository-wide architecture assessment.

## Recommendation Audit

Independently verify each supplied recommendation and classify it as:

- `Correct`;
- `Correct but optional`;
- `Incorrect`;
- `Already addressed`;
- `Invalid premise`.

Give concise evidence for each classification. Missing evidence limits confidence; it does not justify accepting a recommendation as a batch. Recommendation Audit alone does not create a whole-change verdict.
