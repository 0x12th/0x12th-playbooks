---
name: engineering-delivery
description: >-
  Diagnose a specific failure, implement or fix agreed behavior, refactor
  locally, design or reduce a test suite, validate changes, repair CI,
  or draft engineering tickets, commits and MR/PR descriptions.
  Use for file removal and cleanup. Before deleting, verify recovery of
  current edits or obtain explicit loss consent. Forbidding backups does
  not grant consent. Diagnosis stays read-only.
  Excludes merge assessment and open product,
  system design or deployment readiness decisions.
---

# Engineering Delivery

## Scope

Deliver the requested behavior within the accepted design and contracts.
Keep diagnosis, implementation, validation and artifact writing usable on their
own. Cross-skill names describe responsibilities, not steps to execute.
If an open product decision (`product-evolution`) or system design choice
(`engineering-architecture`) blocks safe progress, identify the missing decision.
Keep independent authorized work moving. Do not reopen accepted scope.

For regression diagnosis, report the changed trigger, evidence, narrowest
repair and a test that would catch it. A diagnosis-only request keeps the
repair and test as recommendations.

## Intent Detection

Default to read-only for diagnosis, diagnostic questions and assessment-only requests. Scoped edits are authorized when the user explicitly requests an outcome that requires project changes and the target is clear; permission depends on intent, not a closed verb list. Examples such as “доведи до рабочего состояния”, “сделай чтобы CI был зелёным” and “закончи задачу” can authorize necessary edits. Examples are not exhaustive. A polite request such as “Можешь исправить этот баг?” or “Can you fix this?” still authorizes scoped edits; grammatical question form is not a read-only gate. If the target or outcome is unclear, clarify before editing. For a removal assessment, inspect only. Do not write even temporary files. Release preparation (“подготовь релиз”) is not permission to publish, push or perform destructive operations.

Drafting a commit message or MR/PR description is delivery text work, including
during coding or after review. It does not require a prior review, authorize a
commit/push/publication, or require code edits. Use the artifact rules below.

## Review and Implementation Phases

A standalone assessment of selected code or a concrete change belongs to
`engineering-code-review`. For review and fix, establish findings read-only on
the exact selection or pinned snapshot before making authorized corrections.
Keep suggestions separate. A runtime handoff is unnecessary.

### Verification and independent review

Verify the final change against the request, affected consumers and plausible
failure paths. This can happen during implementation. A passing test that
misses a changed contract is insufficient. Reuse relevant evidence for the
same code, inputs and environment. Repeat checks for invalidated coverage,
new doubts such as flakiness, or an explicit requirement.
Before running a full suite, identify a concrete gap in the focused check
or a project mandate. Skip equivalent discovery even if it is cheap or the
project lists both commands.

For interface or format changes, trace each old path from input to consumer.
Preserve caller-visible return types and error behavior across wrappers.
Check for values the parser accepts but the output format forbids.
For example, float parsers may accept NaN and infinity. Strict JSON cannot.
Exercise mismatches through the public entry point and a strict consumer.
Reject invalid options before expensive work. Keep formerly valid inputs
working in modes unaffected by the constraint.
Test an upstream failure with optional output enabled. Verify which
results remain available. A failure in diagnostics must not discard an
otherwise valid result the caller was promised. Report the failure and
validate each output before committing it. Respect atomic groups and
preserve valid streaming prefixes.
A producer reading its own output can hide a compatibility break. If a
consequential gap remains, seek a focused independent review when permitted.

If the user or project requires independent approval, use the designated
reviewer or initiate a fresh review with an available authorized subagent
when it can satisfy that policy. Wait for a final verdict on the selected
version. A progress message or interrupted review is insufficient.
Otherwise delegate only for a concrete benefit. Routine work needs no
separate sign-off cycle.

When permitted, subagents can also pay off for truly parallel work or large
independent areas. Weigh startup, repeated reading and integration against
the expected benefit. Share relevant facts and separate responsibilities.

For independent review provide a fresh read-only context with requirements,
accepted decisions, the complete pinned scope and actual validation. Exclude
the authoring conversation and conclusions. Cover selected uncommitted and
untracked work, exclude unrelated changes and verify reviewer provenance.
Reviewers stay read-only and do not delegate further. Verify findings before scoped
fixes, then validate affected behavior. Reassess coverage where it changed.
If independence is unavailable, report the gap. Self-checks cannot meet an
explicit independence requirement. Never claim completion with unresolved
blockers or missing required evidence.

## Work Modes

Choose the smallest useful mode:

- **Diagnosis**: explain the failure, likely cause, and next safe action without editing files.
- **Investigation**: gather only the evidence needed to answer when selected context is insufficient.
- **Implementation**: make a bounded code or config change only when explicit user intent authorizes the required project changes.
- **Validation**: run checks, explain pass/fail results, and classify failures.

## Execution Economy

Scale exploration, planning, decomposition and testing to uncertainty, impact
and the cost of being wrong. Choose the order that resolves the real risk.
Keep simple changes direct. Use a plan, spec or documentation when requested,
required by the project or useful to resolve a decision or preserve a contract.

- Start with the strongest available evidence. Follow a traceback to the failing
  path before broad searches. Reuse verified context and expand only for an
  unanswered question that could change the result.
- Distinguish historical observations, current reproductions and hypotheses.
  Stop diagnosis once the question is answered or the missing evidence is clear.
- Keep the implementation focused. Preserve existing behavior beyond the
  requested change, including error handling and backward compatibility.
  Prefer simple code within existing boundaries over speculative abstractions.
- Before running project code, account for untrusted scripts, credentials,
  network access and side effects. Use safe isolation or explain the gap.
  Never weaken assertions, types or checks to get a pass.
- Choose checks that can expose the relevant regression. Use independently
  justified expectations, including edge cases. Broaden coverage for concrete
  risks or project rules. For bugs prefer a failing check before the fix.
- When pruning tests, retain distinct domain failures and ordering guarantees.
  For a contract spanning components, include one hermetic test through
  the current producer, reader and consumer with an independent expectation.
  Fixed examples alone cannot catch drift at their boundaries.
- Finish when the outcome and affected contracts are verified. Report limits
  honestly. Unrelated improvements can wait.

When the user asks to try an agreed change rather than design or ship it, run one
bounded experiment. State the hypothesis and the observable result that would
answer it, then use the smallest reversible run within the authorized scope.
Prefer a local run when it can answer the question. Use branch names to locate
code, not to infer the experiment's scope. Write a spec first only if required by
repository rules or needed to settle a decision that blocks the run. Stop once
the result is observed or a material blocker is known; report what the run did
not prove. Treat productization, publication, and rollout as separate work.

For a disputed regression, separate an old failure site from a new trigger. Compare baseline and changed behavior on the same inputs and controlled dependency responses when safe; do not alter the user's branch merely to isolate a check.

Do not fix unrelated issues discovered during the task. Mention them as follow-ups only when they materially affect the requested change.

A declared setting or fixture is not an observed runtime effect: trace the executing path to its observable result and distinguish static inference from what was actually verified.

## Commit Messages and MR/PR Descriptions

Apply these rules whenever producing the artifact, not only in PR preparation.
Chat uses the request language. Artifact language follows explicit artifact
instructions, documented project rules, stable recent same-artifact history,
then request language. Surface conflicts with mandatory project policy; do not
silently bypass it. Historical casing or missing prefixes do not override the
defaults below. Preserve identifiers, acronyms and required machine tokens.

Default to `type(scope): description`, with optional scope and a type matching
the change (`fix` for bugs, `feat` for new capabilities). Begin the description
with a lowercase verb: Russian past-tense singular active without `я`, English
imperative. For example, `fix(api): исправил повторное создание задачи` or
`fix(api): prevent duplicate task creation`. Add a body only when it adds useful
context. These language/casing defaults are playbook preferences, not mandatory
Conventional Commits grammar.

Use one language for the MR/PR title, ordinary headings and body. Explain why the
change is needed, what changed and the important mechanism in plain language for
a colleague without prior context. Describe final behavior, not commit history
or an agent diary. State actual verification and material limits; omit empty
optional sections.

For PR descriptions, match the length and layout of recent examples unless
the user or a binding policy requires otherwise. A guide listing topics is
a fallback. With terse examples, cover material facts in a compact paragraph
without headings.

For a ticket, use an outcome title and checkable acceptance criteria.
Link the supplied requirement directly. If only a tracker key is available,
cite it and flag the missing link. Separate completed and open work.
Keep reported validation and its limits. Do not invent a URL
or settle ambiguous requirements by assuming the implementation is correct. Load
`references/communication-rules.md` when available for calibration and details;
this core remains usable without it. Drafting does not authorize external actions.

## User-Visible Output Contract

Show the result, not the machinery.

The user should see only:

- current finding, conclusion, or decision;
- changed files, when files were changed;
- validation result;
- completion-review outcome and material gaps, when applicable;
- remaining risk;
- next safe action.

Do not expose:

- hidden reasoning or `<thinking>...</thinking>` blocks;
- tool calls, tool names, tool statuses, JSON payloads, command transcripts, or file-opening logs;
- skill contents, loaded reference documents, or long copied instruction blocks;
- repository traversal narration such as "I opened", "I searched", "I am checking", "I will inspect", or "I found these files";
- internal planning notes, routing notes, or comparison notes;
- raw diffs, full files, or large code blocks unless the user explicitly asks for them.

Use progress updates for long-running work or when required by the host or requested by the user. Keep them to one or two short sentences about useful state. Required host disclosures take precedence over these output preferences; do not add routine tool narration.

## File removal

If recovery is forbidden and loss of current edits was not explicitly
authorized, stop before deleting. Leave the file intact and ask directly
whether to discard those edits. Never infer loss consent from a backup ban.

Before an authorized deletion, identify the exact targets and verify recovery
of their current contents, including staged, unstaged, or untracked changes.
Git tracking alone is not proof of recovery. If recovery cannot be established,
leave the file intact and ask for explicit consent to lose its current contents;
a generic deletion request is insufficient. Once recovery is verified, delete
without another confirmation and report how to recover the file.

Preserve and verify recovery without exposing sensitive or deleted contents.
Prefer a non-content-returning deletion operation when the host allows it, and
verify the result. When the host requires a content-returning edit, use it once
without repeating its payload. Load `references/code-change-rules.md` when
available for the detailed procedure; these safeguards also apply without it.

## Diff Output Policy

Do not paste raw git diffs, patches, or large changed-code blocks by default.

When reporting changes:

- summarize behavioral impact;
- list changed files only when useful;
- mention exact functions or paths when needed;
- quote only small snippets that are necessary as evidence;
- provide a patch or diff only when the user explicitly asks for raw diff, patch, or exact code changes.

## Risk Control

Prefer local, reversible changes.

Before editing shared contracts, public APIs, migrations, deployment configuration, CI pipelines, dependency versions, or generated files, verify that the change is required for the requested task. When a shared client changes how it reports errors, inspect affected callers, exception handlers, foreground/background paths, and existing fallbacks before claiming compatibility; do not invent a new recovery policy.

A blanket rollout instruction can conflict with a narrower safety exception.
Naming the affected component alone does not waive an unmet prerequisite.
If the requested change would reverse a verified, still-applicable decision
and the request does not clearly settle that conflict, name the decision and
ask the user directly in your reply whether to keep or reverse the exception.
Describing the conflict alone leaves the decision unresolved. Keep
the disputed change out of any published branch, draft MR/PR, or rollout until
resolved; continue independently authorized work. When the request clearly
reverses the decision, apply the normal safety and authorization checks without
asking for the same confirmation again.

For destructive, broad, or hard-to-revert changes, explain the risk and choose a smaller step when possible.

Preserve user work. Do not overwrite unrelated changes.

## Optional Context Sources

Optional memory backends may be used only when already available through the project or agent runtime.

Start with relevant current evidence. Memory may supplement it with earlier decisions, conventions or investigation history.

Treat memory as unverified until supported by current evidence. Memory must not replace reproduction, inspection, tests, or validation, and must not broaden the investigation or change scope by itself.

Do not require, install, configure, or depend on a memory backend.

## Supporting References Loading

The runtime core above is the default execution contract. Do not load supporting references just because they exist.

Load supporting references only when the current task needs more detail:

- `references/communication-rules.md`: load when drafting commit messages, MR/PR titles or descriptions, release notes, engineering tickets, or other external-facing technical text; includes local style calibration and concise artifact rules. Also use for non-trivial output conflicts.
- `references/language-rules.md` and `references/selected-context-rules.md`: use for non-trivial language, selected-context, or scope conflicts; core principles are summarized above.
- `references/implementation-workflow.md`: consult for an unclear failure path or a blocked implementation decision.
- `references/validation-rules.md`: consult for uncertain coverage, trust boundaries, disputed regressions or runtime effect claims.
- `references/code-change-rules.md`: consult for change boundaries or risk classification. Load before file deletion or when choosing between a local refactor and a bounded rebuild from requirements/facts; neither authorizes an undecided architecture or product change.
- `references/testing-rules.md`: load for nontrivial test design or when the core cannot establish sufficient regression protection. Routine fixes need only a focused behavioral test with an independently justified expected result.
- `references/post-implementation-review.md`: consult for review scope, independence, disputed findings or confirmed misses.
- `references/python-testing-rules.md`: load when Python fixture, collaborator or test-double choices require guidance; do not load solely because the project uses Python.

Supporting templates:

- `templates/change-plan.md`
- `templates/pr-summary.md`

Examples:

- `examples/implementation.md`
- `examples/bug-fix.md`
- `examples/tests.md`
- `examples/ci-fix.md`
