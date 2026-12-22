# Definition of Done

Use evidence for each applicable item. Apply the change-specific [engineering quality standards](../05-development/quality-standards.md). Explain exclusions and report failed or unavailable checks.

- [ ] The approved scope and every acceptance criterion have verification evidence.
- [ ] Relevant tests, formatting, linting and documentation checks pass. Behavior tests distinguish success from a specific incorrect outcome. Regression checks include reproduction evidence or a documented limitation.
- [ ] Any new technical debt has a documented impact, mitigation and removal trigger. Scope changes have approval.
- [ ] Versioned contracts remain compatible or have an approved migration path.
- [ ] Service ownership, authorization, data protection and security checks hold.
- [ ] Affected AI behavior has grounding, safety and tool-use evaluation results. For affected retrieval or tool paths, verify that adversarial inputs cannot bypass authorization or approval, expose restricted data or cause unintended side effects.
- [ ] Documentation, ADRs and OpenSpec tasks reflect the verified outcome.
- [ ] Required review is complete and no blocking defects remain.

Documentation work needs accurate examples and working links. A spike needs a recorded decision or evidence explaining uncertainty. An epic needs verified outcomes and an explicit disposition for outstanding children.

Local completion means the change is ready for review. Record Done only after required review and integration into main for repository changes, or acceptance of a non-code deliverable. Release and deployment require separate evidence. Agents need explicit approval for any remote transition.
