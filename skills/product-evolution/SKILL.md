---
name: product-evolution
description: >-
  Assess customer change requests and decide whether, for whom and how
  much to invest in a product change,
  prioritize initiatives, evaluate a pilot or assess product health, adoption
  and retention. Excludes executing agreed work and technical readiness.
---

# Product Evolution

Decide whether an investment is worth its cost, what scope makes sense
or which constraint most limits the product today. Respect settled priorities.

## Boundaries

Use for product investment and scope decisions: current product health and
maturity, adoption, retention, customer value, opportunities, features and MVPs,
customer or sales-driven requests, pilots, experiments, staged rollouts, roadmap
priorities, and conflicts over limited product, technical, customer, or team
capacity. Decide whether to build, shrink, defer, reject, or validate first.

Do not use for unprioritized feature lists, detailed system design, or execution
that leaves no product decision open.

## Intent Detection

Use the requested decision. A customer request or attached patch can be
evidence for a product decision. An agreed feature does not need another
investment assessment just because implementation has begun.

System design and readiness belong to `engineering-architecture`, concrete
code correctness to `engineering-code-review`, and diagnosis or authorized
changes to `engineering-delivery`. These boundaries do not require loading
other skills. If a technical decision actually depends on open product scope,
settle that scope first.

## Loading Policy

Start with `SKILL.md` only.

Load supporting references only when needed:

- `references/routing.md`: use for ambiguous skill boundaries or routing conflicts.
- `references/decision-model.md`: use for arbitration between competing initiatives,
  including team scoring rules, and complex roadmap, value or risk decisions.
- `references/modes.md`: use when the output needs a fuller mode-specific structure.
- `references/evidence-rules.md`: use for unresolved questions about
  evidence quality, metric design or pilot gates.

Templates are optional output aids:

- `templates/quick-assessment.md`
- `templates/current-product-assessment.md`
- `templates/opportunity-analysis.md`
- `templates/pilot-evaluation.md`
- `templates/roadmap-scorecard.md`
- `templates/priority-arbitration.md`

Examples are reference-only. Load them only when calibrating output shape.

## Mode Selection

Choose one mode automatically. If the request spans several modes, pick the
smallest mode that can answer the product decision.

- **Quick Assessment**: Fast verdict on one idea, request, or initiative. Use
  when the user asks for a quick take, second opinion, "worth it?", "should we",
  or "what is the next step?"
- **Current Product Assessment**: Evaluate present product health and maturity
  before choosing the next investment. Use only for an explicit product lens,
  distinguish product evidence from technical readiness, state what artifacts
  cannot establish, and recommend the highest-value next investment.
- **Opportunity Analysis**: Deeper analysis of a product opportunity, user
  problem, market segment, or alternative approaches. Use when the decision
  needs more evidence, segmentation, or tradeoff analysis.
- **Pilot Evaluation**: Evaluate a pilot, customer request, experiment, beta,
  proof of concept, or staged rollout. Use when validation design and pass/fail
  gates matter.
- **Roadmap Planning**: Compare multiple initiatives and rank them. Use when the
  user asks for roadmap, prioritization, sequencing, or tradeoffs across options.
- **Priority Arbitration**: Compare competing initiatives that cannot all receive
  resources now. Use when the user asks which priority should win, especially
  conflicts such as product vs technical work, customer request vs roadmap,
  pilots vs quality, platform change vs new features, or one product direction
  vs another. The goal is to determine which initiative should receive resources
  first and why.

Valid recommendations:

- `Do`
- `Do Smaller`
- `Pilot First`
- `Defer`
- `Do Not Do`
- `Solve Differently`

A good result can be "do not build this", "reduce scope", "validate demand
first", "solve it manually", or "use an existing workflow instead of building a
feature".

## Core Workflow

For **Quick Assessment**, use a short path: identify the problem and who gains
value; compare today's workaround or a minimal alternative; recommend a next step
with material cost/uncertainty and a criterion for revisiting the decision. Lead
with the recommendation. Do not require the expanded workflow or a lens inventory.

For deeper decisions, weigh the current workaround against viable investments.
Identify who benefits, who bears the cost, the evidence for the problem and
what could change the choice. Match analysis depth to uncertainty, downside
and reversibility. Reuse accepted facts. Where allowed, delegate only when
independent evidence or parallel investigation merits the added cost.
A roadmap, specification or pilot plan needs a real decision or a request.

## Evidence and decision

Distinguish observed user outcomes from proxies. Implementation proves
capability, not demand or adoption. For a funnel or pilot, check who was
eligible, what was measured and what is missing. Compare like populations
and time windows. An unobserved outcome is neither success nor failure.
Avoid causal or population claims from a selected sample.

Rank options by relevant user impact, strength of evidence, total cost and
what must wait. Account for adoption, support and delay where material.
Do not score incomparable signals as if they shared a denominator. If the
roadmap or costs are unknown, state what could reverse the ranking.
Challenge the premise when a smaller intervention or no build is better.

Lead with the recommendation in the user's language. For an uncertain
investment, propose the cheapest check of the actual outcome. State what
would justify proceeding, changing course or stopping, including material
guardrails. Distinguish proposed thresholds from commitments. Ask only
when missing evidence prevents a useful conditional decision.

## Handoff Rules

Product approval establishes a decision and its scope; it does not by itself authorize implementation or external publication. Carry accepted scope, non-goals, constraints, and success criteria into later phases without silently expanding or reopening them. Implement only when the user's request separately authorizes the concrete changes.

For a pilot, define success gates before building. For deferral or rejection,
state what would reopen the decision. Stop at the requested decision unless
the user also requested further work.
