# Changelog

All notable changes to this repository are documented in this file.

## 0.23.0 - 2026-12-29

### Removed

- Retire the repository shell installer and its dedicated tests. Use Agent Skills CLI for installation and updates; older tags retain their original installer. The installation guide covers migration, pinned versions, and manual copies for unsupported destinations. The legacy multi-home rollback guarantee does not apply to the CLI.

### Validation

- Repository consistency checks and an isolated Skills CLI v1.13.1 install passed. All four complete skill folders matched the source, including custom Hermes profile links. The skill tree is unchanged from v0.22.1; fresh Codex and Zed agent-session discovery was not exercised.

## 0.22.1 - 2026-12-25

### Fixed

- Delivery follows user and host disclosure requirements and explains relevant skill and tool use.
- Delivery and Code Review use untrusted examples only for style. Review verifies provider claims against the pinned change.
- Code Review prefers existing evidence, respects no-write limits on Git metadata and reports authorized fetch effects.

## 0.22.0 - 2026-12-25

### Changed

- Choose verification and independent review by contract risk and applicable project requirements. Reuse valid checks and keep publication separate from drafting.
- Check integration outcomes at the receiver, diagnose stage losses, and preserve promised outputs on partial failure.
- Keep reviews scoped to the requested change. Trace observable effects across retries and distinguish a confirmed blocker from incomplete coverage.
- Check technical feasibility and mixed-version recovery. Base investment decisions on measured user outcomes and identify missing observations.
- Select release scenarios by affected risk on Codex and Zed. Keep the full scenario library for broader audits. A confirmed critical failure blocks release on its first occurrence.

### Fixed

- When a review includes an authorized fix, match the workspace target, apply the confirmed correction and verify it. Report any unapplied fix explicitly. Review alone remains read-only. (#26)

### Validation

- Targeted Codex and Zed scenarios covered all four skills. The review-and-fix follow-up checked real file changes and a workspace where the correction was already present. The full historical scenario catalog was not run.

## 0.21.1 - 2026-12-13

### Fixed

- Include a focused regression scenario with each confirmed blocking finding in a Critical operation. Describe the failure sequence and the invariant to assert within that finding. (#23)
- Ask whether the triggering input is supported and block the selected-code verdict when the missing contract determines merge safety. (#25)
- Define the formatter simplicity evaluation by output equivalence. Keep a separate control where the architecture explicitly requires delegation to the existing formatter. (#23)

### Validation

- The maintainer approved a one-time exception to the full Codex and Zed behavioral release gate for `v0.21.1`. Both clients passed 26 of 70 groups across the evaluated revisions. Eleven groups passed on the released skill revision, fifteen have passing evidence on earlier revisions, and forty-four have no completed evaluation. The full gate applies to future releases.

## 0.21.0 - 2026-12-11

### Changed

- Scale code-review depth per operation using Basic, Production, and Critical profiles. Require evidence of a concrete risk before asking for retry, concurrency, or scalability safeguards, and keep correctness, security, and data-integrity checks at every depth. (#21)
- Assess implementation simplicity in general reviews. Flag unnecessary complexity only when it has a concrete cost and a viable smaller alternative. Evaluate retries against the accepted write-order contract. (#21)
- Require behavioral evaluation on Codex and Zed for release; record Hermes and other optional runtimes separately. Update bundle metadata and pinned installation instructions to `v0.21.0`.

### Added

- Add behavioral scenarios for low or unknown workload, retry ordering, low-volume critical effects, and justified versus unnecessary complexity. (#21)

### Validation

- The maintainer approved a one-time exception to the full Codex and Zed behavioral release gate for `v0.21.0`. Full behavioral coverage remains unverified. The gate continues to apply to future releases.

## 0.20.0 - 2026-12-08

### Changed

- Recommend Agent Skills CLI for installation and updates. Document migration and explicit Codex, Hermes, and Zed targets. Keep the shell installer available for custom destinations and compatibility. (#16)
- When asked to try an agreed change, define an observable success criterion and run the smallest reversible experiment within the authorized scope. (#17)
- Ask for focused clarification before publishing a change that would ambiguously reverse a deliberate decision. Continue unrelated authorized work. (#18)
- Scale investigation, validation, and independent completion review to the risk of the change. Preserve explicit review requirements, use isolated baselines, and distinguish historical evidence from reproduction and hypotheses. Add behavioral scenarios and metrics for evaluating the guidance. (#19)
- Update bundle metadata and pinned installation instructions to `v0.20.0`.

### Validation

- The maintainer approved a one-time exception to the full Codex/Hermes/Zed behavioral release gate for `v0.20.0`. Full cross-runtime behavior remains unverified. The gate continues to apply to future releases.

## 0.19.0 - 2026-11-24

### Added

- Require a fresh-context completion review after feature or behavior-changing implementation, with a complete captured result and an explicit fallback when independent review is unavailable.
- Add an independent review brief and a conditional simplicity/integration perspective for concrete structural questions.
- Add a bounded findings-verification, correction and re-review cycle with verified independent review reuse, plus guidance for learning from confirmed missed findings.
- Document adoption, optional Kodus configuration and source approaches; add seven maintainer behavioral scenarios for the completion workflow.

### Changed

- Update pinned installation instructions and bundle metadata for `v0.19.0`.

### Validation

- The maintainer approved a one-time exception to the full Codex/Hermes/Zed behavioral release gate for `v0.19.0`. Limited ChatGPT probes are not a substitute; full cross-runtime behavior remains unverified. The gate for future releases is unchanged.

## 0.18.1 - 2026-11-14

### Fixed

- Attribute GitHub CI evidence to the revision actually tested, accept verified merge-result and merge-queue coverage for their exact composition, and reject stale or unrelated results.
- Align prepared review comment status with the existing explicit-publication boundary; report actual publication outcomes rather than an unconditional dry-run status.
- Remove unsupported product assumptions and distinguish missing documentation from unverified runtime controls in architecture examples.

### Changed

- Shorten the `engineering-delivery` entry point and move the detailed deletion procedure to its existing reference, preserving standalone authorization and recovery safeguards for current tracked and untracked contents.
- Separate architecture recommendation confidence from practical priority and compare local changes with new components using total cost and risk.
- Update pinned installation instructions and bundle metadata for `v0.18.1`.

### Added

- Extend behavioral scenarios for CI provenance, publication status, standalone deletion recovery, conditional product ranking, and architecture evidence gaps and priorities.

### Validation

- Local skill structure/resource checks, isolated installer regressions, and `git diff --check` passed for the prepared release.
- Maintainer explicitly approved a one-time exception to the full Codex/Hermes/Zed behavioral gate for this release. Fresh cross-runtime behavioral evaluation remains unverified; the gate for future releases is unchanged.

## 0.18.0 - 2026-11-07

### Changed

- Preserve confirmed requirements and accepted architecture decisions across follow-ups; solve bounded design questions at the narrowest sufficient layer and distinguish proposals from accepted backlog changes.
- Align skill authorization and handoff boundaries so explicit scoped approval is preserved without repeated permission requests; keep review read-only until a separately authorized action is requested.
- Make commit-message and MR/PR drafting an explicit delivery responsibility during development and after review, with consistent artifact language, conventional prefixes, lowercase opening verbs, and concise descriptions grounded in actual changes and checks.
- Consolidate Product scope and intent guidance, moving prompt examples to an optional routing reference while preserving its workflow and safeguards.
- Clarify that validation commands require attention to untrusted code, secrets, network access, and shared-state mutations without adding approval gates to routine local checks.
- Update pinned installation instructions and bundle metadata for `v0.18.0`.

### Fixed

- Reconcile review core, comment-preparation, and GitHub/GitLab references: preparing comments remains dry-run, while explicitly requested publication requires an available write tool, a confirmed current target, and applicable findings; unavailable publication must not be reported as completed.
- Separate chat language from commit and MR/PR artifact language, avoid treating personal description-style preferences as merge blockers, and replace fixed English PR sections with a concise guide.

### Added

- Add a bounded scheduler API design example, architecture decision-convergence scenarios, evaluator-only review-contract regressions, and commit/MR writing scenarios.

### Validation

- Local skill structure/resource checks, isolated installer regressions, and `git diff --check` passed for the prepared release. Skill and installer checks also passed in GitHub Actions on merged `master` commit `5206bc4`.
- Maintainer explicitly approved an exception to the full Codex/Hermes/Zed behavioral gate for this release. Fresh cross-runtime behavioral evaluation remains unverified; the gate for future releases is unchanged.

## 0.17.0 - 2026-09-25

### Changed

- Separate primary requirements, their interpretation in design, and reachable code/test behavior in concrete code review; clarify ambiguous product, architecture, and merge-safety comparisons.
- Attribute regressions by comparing baseline and changed paths under the same inputs and controlled dependency responses; distinguish configured or fixture-backed behavior from observed runtime effects.
- Treat changes to shared-client error signaling as consumer-visible and check affected exception handlers and existing recovery paths without introducing new business policy.
- Update pinned installation instructions and bundle metadata for `v0.17.0`.

### Added

- Add five behavioral scenarios for contract reconciliation, regression triggers, runtime effects, shared-client recovery, and PR routing.

### Validation

- Local structural and resource-link checks and `git diff --check` passed; the installer check was not run locally because it performs temporary installations and Git commits.
- Seven paired exploratory Zed subagent probes compared `v0.16.0` with this revision: one changed the contract-review verdict, while the others did not demonstrate an improvement. These probes do not satisfy the cross-runtime release gate.
- Maintainer explicitly approved an exception to the full Codex/Hermes/Zed behavioral gate for this release. Cross-runtime behavioral evaluation remains unverified; the gate for future releases is unchanged.

## 0.16.0 - 2026-09-08

### Changed

- Calibrate technical text and review comments from available venue examples, while preserving explicit user style, required fields, facts, and safety constraints.
- Clarify concise PR descriptions, release notes, and actionable engineering tickets without adding publication or implementation authority.
- Distinguish local refactoring from bounded reconstruction based on verified requirements, preserving compatibility and unresolved architecture/product decisions.
- Strengthen testing guidance with independent expected results, meaningful regression protection, cross-layer checks, and consolidation that preserves distinct failure domains.

### Added

- Add behavioral scenarios for style priority, ticket drafting, bounded reconstruction, independent test expectations, and preservation of distinct test semantics.

### Validation

- Published with explicit maintainer approval of an exception to the full Codex/Hermes/Zed behavioral gate. Cross-runtime behavioral evaluation for this release is not verified; the gate for future releases is unchanged.

## 0.15.0 - 2026-09-06

### Validation

- Released with maintainer approval of an exception to the full Codex/Hermes/Zed behavioral gate. Targeted Hermes checks were completed; the full cross-runtime suite was not verified. The gate for future releases is unchanged.

### Fixed

- Preflight every installer destination, reject unsafe/symlink/source-overlapping paths, and deduplicate physical destination aliases before publication.
- Stage complete bundles before publishing; restore previous managed folders across all selected homes after publication failures or handled interrupts, retaining recovery backups if rollback fails.
- Check tar archive creation separately from extraction so producer errors cannot silently install partial bundles.
- Honor the requested master branch, reject unresolved parent traversal without recursion, require fresh copy destinations, and keep temporary archives outside the skill namespace.
- Require verified recovery of current file contents before deletion; remove the universal product scoring formula in favor of evidence-based comparison.

### Changed

- Include the existing active Hermes home in default installation without scanning other profiles; document local/external precedence, manual duplicate migration, transaction limits, and historical pinned-installer behavior.
- Add sandboxed installer regressions for target safety, copy/archive/rename failures, interrupt recovery, backup retention, and Hermes defaults.

- Shorten architecture to a standalone safety/decision core, mode table and direct resources; retain full technical-evolution coverage and bounded focused review.
- Consolidate cross-skill routing documentation, default bare project review to Quick Scan, and make delivery edit permission intent-based rather than verb-gated.
- Separate lightweight Selected Code review from change-set evidence acquisition; describe provider evidence semantically and review/fix as phases without a runtime handoff requirement.
- Give Product Quick Assessment a bounded workflow and add required/forbidden behavioral scenarios; static checks remain structural, including mode-table parsing.
- Remove the final repeated delivery output section after a bounded Hermes comparison; synchronize architecture references and templates with the decision-first core.

## 0.14.0 - 2026-08-31

### Added

- Added the standalone `engineering-code-review` skill for selected code, diffs, patches, commits, branches, GitLab merge requests, GitHub pull requests, incremental re-review, recommendation audit, and read-only comment preparation.
- Added immutable snapshot, evidence completeness, trust-boundary, coverage, finding, verdict, discussion, and large-change contracts.
- Added a Russian `concise-peer` review-comment baseline, report/comment templates, read-side provider references, representative examples, and anti-examples.
- Added behavior scenarios for four-skill routing, verdicts, attribution, unknown contracts, local-state safety, provider fallback, hostile content, discussions, re-review, large changes, and comment style.

### Changed

- Moved concrete code-review ownership out of `engineering-delivery` and added explicit review-to-delivery and architecture handoffs.
- Updated README, selection/bootstrap/installation/structure guidance, and manifest metadata for the `v0.14.0` four-skill bundle and pinned installation commands.
- Strengthened structural checks for frontmatter, names, descriptions, manifest registration, synchronized modes, bundled resources, and delivery ownership separation without locking exact prose.
- Made installer checks discover all managed skills dynamically and documented the warning-only migration path for an unrelated neighboring `code-review` skill.
- Kept provider reads and comment preparation in the first version; external provider actions belong to provider-specific adapters.

## 0.13.1 - 2026-08-28

### Changed

- Improved delivery deletion guidance so exact targeting and recoverability take precedence over transcript noise.
- Expanded cross-runtime deletion evaluation to preserve unselected adjacent files and reject destructive output-control shortcuts.
- Updated installation metadata and pinned examples for `v0.13.1`.

## 0.13.0 - 2026-08-02

### Added

- Added a Current Product Assessment mode that separates product evidence from technical readiness and recommends the highest-value next investment.
- Added cross-runtime scenarios for current-product routing, evidence discipline, and quiet authorized deletion.
- Added installer regression coverage for explicit, default, fallback, tar-only, and piped pinned-ref installations.

### Changed

- Renamed bundled skill support directories from `docs/` to the conventional `references/` layout and validated referenced resources in CI.
- Made installed copies of the three managed skill folders authoritative so updates remove stale files while preserving unrelated neighboring skills.
- Tightened delivery output guidance so authorized deletions do not expose removed file contents.
- Updated installation metadata and pinned examples for `v0.13.0`.

### Fixed

- Prevented piped installer runs from trusting a decoy `./skills` directory or bypassing the requested Git ref.

## 0.12.0 - 2026-07-18

### Added

- Added stable cross-agent behavior evaluation scenarios for Codex and Claude.
- Added Python-specific testing guidance for realistic fixtures, component tests, controlled external boundaries, and narrow legacy exceptions.

### Changed

- Made delivery reviews verdict-first and separated blocking findings, validation gaps, and optional improvements.
- Added premise verification and explicit classification for external review recommendations.
- Added technical dispositions to architecture recommendations so agents distinguish required work, next safe steps, deferred ideas, and changes that should not be implemented.
- Tightened scope and exploration discipline while preserving host-runtime disclosure requirements.
- Shifted testing guidance from mock-driven implementation checks toward observable behavior, regression confidence, and refactoring safety.
- Updated installation metadata and pinned examples for `v0.12.0`.

## 0.11.0 - 2026-06-27

### Added

- Added default installation into existing `~/.agents`, `~/.claude`, and `~/.codex` agent homes.
- Kept first-time fallback installation into `~/.agents/skills` when no supported agent home exists.

### Changed

- Tightened `engineering-delivery` user-visible output rules to report results without tool traces, raw command transcripts, copied skill contents, or internal planning notes.
- Tightened `engineering-architecture` progress and final response rules for decision-oriented output during long-running work.
- Updated installation metadata and pinned examples for `v0.11.0`.

## 0.10.1 - 2026-06-12

### Fixed

- Compressed the `engineering-architecture` skill description so Zed can load it within the 1024-byte metadata limit.
- Kept the `engineering-architecture` description as valid folded YAML frontmatter after compression.
- Updated installation metadata and pinned examples for `v0.10.1`.

## 0.10.0 - 2026-06-12

### Added

- Added `install.sh` for one-command skill installation from a local clone or `curl`.
- Documented quick install, pinned install, custom target, and local clone install flows.

### Changed

- Updated installation metadata and pinned examples for `v0.10.0`.
- Added Markdown block spacing in `engineering-architecture` to prevent preview list merging.

## 0.9.0 - 2026-06-12

### Changed

- Made `product-evolution` soft-auto for obvious product investment, MVP, roadmap priority, customer request, and feature scope prompts.
- Expanded `engineering-architecture` routing to own production readiness, deployment readiness, release readiness, runtime resource review, VPS/server fit, operational readiness, current/target architecture assessment, and capacity/scaling review.
- Added `Deployment Readiness Review` mode to `engineering-architecture`.
- Strengthened `engineering-delivery` guards so readiness, resource, VPS/server fit, and current/target architecture questions require architecture assessment first.

## 0.8.1 - 2026-06-07

### Changed

- Expanded README `product-evolution` usage with manual invocation, modes, and example prompts.

## 0.8.0 - 2026-06-07

### Added

- Added `product-evolution` as a manual-only product decision skill.
- Added Priority Arbitration for competing product, technical, customer, and team initiatives.

### Changed

- Split responsibilities into `product-evolution` -> `engineering-architecture` -> `engineering-delivery`.
- Removed product decision ownership from `engineering-architecture`.
- Added product and architecture decision guardrails to `engineering-delivery`.
- Updated README, installation docs, selection docs, repository structure docs, and manifest metadata for `v0.8.0`.

## 0.7.0 - 2026-06-07

### Changed

- Renamed `engineering-architecture-review` to `engineering-architecture`.
- Added Product Evolution as an architecture review perspective for future features, broader usage, roadmap, scaling, migration, and evolution requests.
- Defaulted project-wide reviews with product evolution or roadmap requests to Full Review + Product Evolution.
- Strengthened Full Review output to include the selected repository, evidence, current architecture model, strengths, constraints, ranked findings, product evolution analysis, roadmap or next safe steps, and uncertainty.
- Added Product Evolution output requirements for current capabilities, adjacent use cases, expansion opportunities, evolution constraints, and the recommended next slice.
- Added guardrails for Focused Review selection, optional roadmaps, target architecture, diagrams, expansion opportunities, multi-root workspaces, and raw diff output.
- Added an `engineering-delivery` diff output policy so implementation and review reports summarize changes instead of dumping raw diffs by default.
- Updated README, installation docs, and manifest metadata for the `v0.7.0` release.

## 0.6.1 - 2026-06-06

### Changed

- Simplified installation examples by removing the redundant `.DS_Store` rsync exclusion.
- Removed local `.DS_Store` artifacts from the skill tree.
- Updated README, installation docs, and manifest metadata for the `v0.6.1` release.

## 0.6.0 - 2026-06-06

### Added

- Added a lightweight GitHub Actions consistency check for skill metadata.
- Added `.github/scripts/check_skills.py` to validate skill modes, raw skill URLs, README skill references, installation commands, and unregistered skill folders.
- Added a memory query policy for optional context sources.

### Changed

- Updated installation examples to use `rsync` instead of `cp -R`.
- Changed `engineering-delivery` supporting docs guidance so the runtime core remains in `SKILL.md` and supporting docs are loaded only when needed.
- Synchronized `engineering-delivery` manifest modes with `SKILL.md`.
- Updated README, installation docs, and manifest metadata for the `v0.6.0` release.

## 0.5.1 - 2026-06-05

### Improved

- Strengthened `engineering-delivery` entrypoint guidance with an explicit inspect-change-validate-report execution loop.
- Added delivery risk control guidance for local, reversible changes and high-risk edits to shared contracts, public APIs, migrations, deployment configuration, CI pipelines, dependency versions, and generated files.
- Added a manifest principle that optional memory never replaces current evidence.

### Fixed

- Normalized README references to supporting `docs/`, `templates/`, and `examples/` directories.
- Updated installation examples and manifest metadata for the `v0.5.1` release.

## 0.5.0 - 2026-06-05

### Added

- Added optional memory context guidance, including optional GBrain support, while keeping memory supplemental and non-required.
- Added `docs/optional-context-sources.md` with trust-order rules for optional context sources.
- Added optional memory safeguards to both engineering skills so current repository evidence, selected context, tests, logs, diffs, validation results, and explicit user instructions remain the source of truth.
- Added risk-based delivery safeguards for execution loops, validation confidence, regression prevention, code review evidence, and high-risk code changes.

### Changed

- Reorganized the README around repository purpose, skill responsibilities, installation, automatic selection, usage, optional memory, and supporting docs.
- Updated installation examples and manifest metadata for the `v0.5.0` release.
- Tightened architecture exploration guidance so full reviews start with a bounded hotspot pass and stop when additional evidence no longer changes the recommendation.

### Fixed

- Removed skill-level dependency on repository-level optional memory docs so standalone skill-folder installs still have the required memory safeguards.
- Clarified that GBrain is optional and should be used only when already available through the project or agent runtime.

## 0.4.0 - 2026-06-05

### Added

- Added evolutionary architecture guidance: Current State → Next Safe Step → Intermediate State → Next Safe Step → Target Architecture.
- Added anti-futurism rules that require explicit justification before proposing new services, brokers, adapters, runtimes, or platform components.
- Added stricter selected-context priority for named services, modules, migrations, proposals, and selected code.

### Changed

- Moved always-used language, communication, selected-context, exploration-budget, anti-overengineering, and economics rules into `engineering-architecture-review/SKILL.md`.
- Reduced routine loading policy to `SKILL.md` only, or `SKILL.md` plus one directly relevant supporting document.
- Reframed migration output around next safe steps and intermediate states rather than target-first planning.
- Updated examples and templates to avoid explicit skill invocation and process narration.
- Compacted `engineering-architecture-review/SKILL.md` while preserving selection, loading policy, and behavior.
- Replaced language-specific examples with author/input-language guidance and English selection examples.
- Made the architecture review decision model explicit without changing skill responsibilities.

### Fixed

- Hardened communication rules against process narration, investigation narration, repository traversal narration, thinking traces, and mixed-language explanatory prose.

## 0.3.3 - 2026-06-04

### Fixed

- Reformatted skill frontmatter descriptions as YAML folded scalars for better parser compatibility and readability.

## 0.3.2 - 2026-06-03

### Improved

- Tightened communication rules to suppress implementation planning notes, internal comparison notes, and reasoning about what should be copied, reused, adapted, or investigated.
- Added stricter single-language response guidance and explicit mixed-language failure criteria.
- Updated README, installation docs, and manifest links to the current `v0.3.2` release and `master` branch.

## 0.3.1 - 2026-06-03

### Added

- Added generic project prompt selection guidance for short requests such as "Look at this project" and "What would you improve?"

### Improved

- Clarified that generic project-level prompts should use `engineering-architecture-review` in quick scan mode unless the user explicitly asks for implementation, tests, fixes, or diff review.
- Clarified that a dirty worktree is not selected context for delivery code review mode.

## 0.3.0 - 2026-06-03

### Added

- Added `engineering-delivery` skill for implementation, bug fixes, tests, CI fixes, validation, PR preparation, and local refactoring.
- Added skill-level docs for language rules, selected-context priority, communication discipline, validation, implementation workflow, code-change rules, code review rules, and testing rules.
- Added delivery code review mode for reviewing selected code, diffs, and PRs without turning them into architecture audits.
- Added architecture decision support mode.
- Added explicit architecture exploration budgets.
- Added dedicated anti-overengineering rules.
- Added `manifests/skills.json` as machine-readable skill metadata.
- Added automatic selection guidance and `docs/agent-bootstrap.md` for project-level agent instructions.
- Added repository docs for installation, skill selection, repository structure, and authoring guidelines.

### Changed

- Renamed and repositioned the repository as `0x12th-playbooks`.
- Decomposed the monolithic architecture skill into a compact `SKILL.md` plus supporting docs.
- Clarified architecture and delivery skill boundaries.
- Improved automatic skill selection through stronger frontmatter descriptions and intent examples.
- Clarified that install paths are examples and should match each agent setup.
- Reduced default repository-wide exploration.
- Moved implementation work out of `engineering-architecture-review` and into `engineering-delivery`.

### Removed

- Removed architecture implementation mode.
- Removed planned platform-specific manifests for Zed, Claude Code, and Codex until a real automated consumption scenario exists.

## 0.2.0 - 2026-06-01

### Added

- Architecture Decision Framework for challenging assumptions, comparing alternatives, validating problem existence, and applying confidence gates.
- Evidence Collection Rules for bounded quick scans, stop conditions, early findings, and finding quality.
- Prioritization and cost/benefit guidance that separates severity from what should be worked on next.

### Changed

- Design challenge mode now argues against weak proposals instead of only improving them.
- Quick scan mode now favors fewer high-value findings, disciplined exploration, and concise findings-only output.
- Review mode and implementation mode are now explicitly separated.

### Improved

- README installation flow now surfaces setup earlier and pins examples to `v0.2.0`.
- Examples now match the updated quick scan and design challenge output formats.

## 0.1.0 - 2026-05-31

### Added

- Initial `engineering-architecture-review` Zed Agent Skill.
- Architecture review workflow for quick scans, focused reviews, full reviews, implementation mode, and design challenge mode.
- Severity model: Critical, High, Medium, Low.
- Finding format covering problem, impact, root cause, proposed solution, complexity, risk, expected benefit, and evolution cost.
- Evolution-cost guidance covering operational cost, team cognitive load, migration cost, 1-3 year maintenance cost, and complexity delta.
- Organizational review guidance for ownership clarity, team autonomy, cross-team dependencies, and process problems disguised as architecture problems.
- Performance review guidance for CPU, memory, queues, network, database contention, resource utilization, and capacity limits.
- Migration review guidance for incremental rollout, old/new path coexistence, rollback, correctness validation, and observability.
- Communication rules to avoid filler commentary, exposed internal thinking, and unnecessary narration.
- Supporting templates for checklists, architecture review reports, improvement roadmaps, task breakdowns, and ADR drafts.
- Example outputs for quick scan, focused review, design challenge, and implementation mode.
