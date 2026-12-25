# Feature Review Workflow

Delivery and Code Review work independently. Keep them on the same revision
when using them together. No additional framework or provider is needed.

## Adoption

Verify the result against the request, affected contracts and likely failures.
When user or project rules require independent review, obtain it or disclose
the unmet requirement. Otherwise consider whether fresh judgment can resolve
a material risk more effectively than direct evidence. High stakes warrant
stronger verification even when no delegation is useful.

An independent reviewer gets a fixed snapshot of the agreed scope, requirements,
accepted constraints and validation, without the authoring discussion. A
focused question about a new state owner can merit its own assessment. Its
verdict covers only that question. Never count self-review as independent.

Verify findings before fixing them. Check the impact of corrections and carry
forward valid coverage. Reopen review for an explicit requirement, a material
unresolved question or lost coverage that warrants it. See Delivery's
verification guidance and optional post-implementation review reference.

For learning from human feedback, start with a confirmed missed finding and its
original evidence. Propose a deterministic check for a mechanical mistake, a
short reviewer standard for a judgment call, or a context pointer for missing
information. Avoid expanding permanent instructions after every routine run.

## Optional Kodus / Kody Setup

Inspect the configuration used by your deployed version and repository before
changing it. A selected model does not establish what context or checks run.

- Check `repoInstructionsEnabled`, applicable project instruction files and
  the requirements/task source actually supplied to the reviewer.
- Check excluded paths, enabled `reviewOptions`, suggestion limits and
  `suggestionControl.severityLevelFilter`. Explain missing findings before
  raising severity or disabling useful noise filters.
- Add a small number of project-specific Kody Rules for recurring confirmed
  issues. State the affected scope, concrete consequence and a good/bad example.
  Keep optional simplification distinct from a merge blocker.
- Compare findings on the same revision with local independent review. Do not
  infer the cause of a difference from the model name or the tone of a comment.

Use the project's short review standards as the common source for local reviewers
and configured provider rules. Verify each tool actually loads the relevant
material; installing a local skill alone does not configure a remote reviewer.
This guide does not change a connected service or publish comments.

## Check the Benefit

Use a small set of past changes with confirmed missed findings and clean controls.
Review the original pre-fix snapshots in fresh contexts; keep old comments and
expected answers with the evaluator. Compare confirmed detection, misses, false
findings, review rounds and human time. A same-model fresh-context comparison is
a useful starting point before changing models. Do not equate more comments or
implementer agreement with quality. Use [Behavior Evaluation](behavior-evaluation.md)
for the maintainer method and capability coverage; local probes do not replace
the Codex/Zed release gate.

## Source Approaches

These are design references, not runtime dependencies or verbatim policy imports:

- [Superpowers requesting-code-review](https://github.com/obra/superpowers/blob/main/skills/requesting-code-review/SKILL.md): independent evaluation with explicit requirements and revision range.
- [Anthropic feature-dev, quality review](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/feature-dev/commands/feature-dev.md): separate correctness, simplicity and project-fit perspectives.
- [Matt Pocock code-review](https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md) and [retro](https://www.aihero.dev/skills-retro): requirements/standards checks and learning from confirmed misses.
- [Anthropic review practice](https://claude.dev/blog/solving-code-review-at-anthropic/): verification of findings, bounded re-review and evaluation against historical changes.
- [Kodus configuration](https://github.com/kodustech/kodus-ai/blob/main/default-kodus-config.yml) and [Kody Rules](https://kodus.io/en/setting-up-kody-rules-for-code-reviews/): version-specific configuration and scoped reviewer rules.
