# Post-Implementation Review

Use for requested independent review or a material concern where fresh
judgment justifies the cost. Respect host permissions. Delivery owns fixes.
`engineering-code-review` provides review guidance when needed.

## Independence and coverage

- Capture the agreed scope at its resolved base and final state. Whole-feature
  review includes all relevant commits and selected staged, unstaged and
  untracked contents, excluding unrelated work. Use immutable IDs or an exact
  local inventory. Never switch, stash, reset or commit merely for review.
- Provide requirements, accepted constraints and rationale, project rules,
  relevant dependencies and actual validation tied to that snapshot. Exclude
  the author's discussion, self-assessment and competing verdicts. Reviewers
  stay read-only and do not delegate further or publish.
- Reuse independent evidence only with known provenance and applicable coverage.
  A stale snapshot or unknown origin cannot establish independent approval.
  If a fresh context is unavailable, state what was checked and what remains
  unmet. A same-session role change is self-review.

## What merits further work

For whole-feature review cover requirements, correctness, integration and
simplicity. A focused review answers the assigned question. For example, test
whether removing an adapter would duplicate policy or break actual consumers.
A focused opinion alone cannot clear the whole feature. Preserve justified
boundaries. A clean result is valid.

Verify disputed findings against the snapshot, a reachable counterexample or
a focused check. Distinguish defects, optional improvements, already addressed
issues, incorrect premises and missing evidence. Deduplicate by cause.
Fix confirmed in-scope defects and verify affected paths. Avoid redesign,
new product decisions or publication without authorization.

Carry forward unaffected coverage. Seek further review only for a requirement,
a material unresolved question or lost coverage that warrants independent
judgment. Re-pin changed inputs and restore necessary coverage before relying
on a verdict. Report actual checks and remaining blockers. Never repeat reviews
just to produce an empty report.

## Learn from Confirmed Misses

After a substantive human review or a request to improve the process, examine
confirmed missed findings using the original snapshot and evidence. Identify
whether the gap was missing context, an unenforced check, an unclear standard or
a missing review step. Do not treat every accepted comment as a universal rule.

Propose the smallest reusable change: a deterministic check for mechanical
violations; a short reviewer standard with an example for judgment calls; a
context pointer for undiscoverable evidence. State the episode, intended benefit,
where the change belongs and how to check both detection and false positives.
Keep proposals separate from accepted project policy. Routine completion does
not authorize editing instructions or accumulating new rules after every run.
