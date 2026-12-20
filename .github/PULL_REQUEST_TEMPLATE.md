<!-- markdownlint-disable-file MD041 -->

## Summary

Lead with the outcome and any blocking risk or decision. Summarize the change without copying the issue. Identify unresolved assumptions and their impact.

<!-- Keep Summary, Related issues, Testing and verification, and the checklist. Remove other sections when irrelevant. Explain any skipped check that affects confidence. -->

## Related issues

Link existing issues and identify which acceptance criteria this resolves.

## Change type

Identify the work type and affected components.

## Scope

Describe scope, exclusions and any temporary workaround, its impact and removal trigger.

## OpenSpec and architecture references

Link proposals, specification changes and ADRs.

## API and event contract impact

Describe versioning and compatibility checks.

## Database and migration impact

Describe ownership, migration sequence and recovery.

## Security and AI safety

Cover authorization, approvals, sensitive data handling and relevant AI evaluations.

## Testing and verification

Separate expected outcomes from observed results. List commands run, failures, skipped checks and remaining risks. Support performance claims with comparable baseline and post-change measurements. For fixes, include evidence the check detects the defect or explain why reproduction was unavailable.

## Screenshots or demonstration

Include synthetic examples for visible changes.

## Documentation updates

Link affected guidance and requirements.

## Deployment and rollback considerations

Explain rollout dependencies and recovery steps.

## Definition of Done checklist

- [ ] I reviewed the diff for unrelated changes and verified each claimed outcome against evidence.
- [ ] I checked any AI-assisted work against the quality guide in `docs/04-ai-engineering/ai-content-quality.md` and verified its claims and references.
- [ ] Applicable tests, linting and compatibility checks pass.
- [ ] Security, service boundaries and AI impacts are reviewed.
- [ ] Documentation and specification tasks are current.
- [ ] Required reviews are complete and blocking findings resolved.
