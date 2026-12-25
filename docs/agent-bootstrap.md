# Agent Bootstrap

Use this short text in `AGENTS.md`, `CLAUDE.md`, or similar project instructions when installed skills are not reliably discovered. Maintainer routing semantics and examples live in [Skill Selection](skill-selection.md); the copied text has no dependency on repository docs.

```text
Use relevant installed 0x12th-playbooks skills by the primary requested decision:
- product-evolution: product value, investment, scope, priorities or explicit product health/adoption.
- engineering-architecture: technical design/evolution, generic project/repository review and readiness.
- engineering-code-review: read-only selected-code or concrete change-set review and dry-run review comments. Standalone code needs no Git/provider inventory.
- engineering-delivery: diagnosis, validation, authorized implementation, commit messages and MR/PR descriptions. Diagnostic questions and assessment-only requests remain read-only; explicit requested outcomes requiring changes authorize scoped edits when the target is clear (including “доведи до рабочего состояния”, “сделай чтобы CI был зелёным”, “закончи задачу”). Release preparation is not permission to publish/push or act destructively.

Keep accepted decisions and authorization limits. Apply delivery's artifact rules for drafts. Review and fix means read-only findings before scoped changes. Use additional skills only for separate decisions or missing guidance. Verify the result and affected contracts. Reuse applicable evidence. Report remaining gaps. No automatic delegation. Respect explicit independence requirements.

Follow user and host disclosure requirements. Explain skill use when asked or relevant to the outcome.
```
