# AI content quality

Apply these checks to assistant replies, documentation, issues, specifications, code and reviews. Use only the checks relevant to the work. Keep the review internal unless the reader needs the evidence.

## Answer the actual question

- Lead with the answer, decision or blocker. For a simple question, a sentence and a link may suffice. For complex work, put blocking risks and decisions first, then evidence needed to act. Link optional background. Omit empty categories and repeated conclusions.
- Use plain language and project-specific examples. Remove repeated summaries, generic praise, unrelated history and decorative formatting. Keep essential constraints, exceptions and trade-offs.
- Recheck the request before delivery. Address each requested outcome once. Preserve meaningful human edits and avoid unrelated changes.

## Check claims and decisions

- Before acting and after interruptions, reconcile the latest request with approved scope, decisions and the current working tree. Drop superseded assumptions. If a conflict affects the outcome, surface it before proceeding.
- Refresh volatile evidence when it affects a decision. Recheck issue status in GitHub, inspect the current revision for implementation claims and consult version-matched official guidance for changing APIs. If unavailable, identify the last verified source and what remains uncertain.

- Use the [context index](../00-context/context-index.md) to locate authoritative records. Verify issue numbers, links, APIs, versions and numerical claims against current evidence. Mark hypothetical examples clearly. Use placeholders when no real reference is known.
- Separate observed behavior, approved decisions, proposals and assumptions. State uncertainty and its impact. Never infer implementation from a plan or invent requirements, estimates, sources or results.
- Look for contradictory evidence. Challenge unsupported premises respectfully. Explain the rationale, trade-offs and any new evidence that changes a recommendation.
- Before creating documentation, search for an existing owner of the topic. Update that source unless a distinct audience or task needs a separate document. Consolidate duplicate rules and repair stale references.
- Make each procedure usable on its own. Include the essential action, prerequisites and expected result locally. Link directly to the authoritative section for detail. Avoid chains of indexes. Trace requirements to issues, contracts and checks.
- Use tools to answer a concrete question. Reuse valid results and existing authorization. Ask again only if scope, risk or permissions change materially.

## Design for verification

- Choose the smallest maintainable change that meets the requirement. Follow existing conventions and service boundaries. Introduce abstractions only for demonstrated duplication or a concrete requirement. Explain why existing tools or a simpler design cannot meet the need before adding dependencies or scaffolding. Measure before optimizing.
- Disclose shortcuts and deferred work. State the impact, mitigation and trigger for removal. Link existing follow-up work when available. Do not defer unmet acceptance criteria without approval.
- Write acceptance criteria as a condition, observable outcome and verification method. For example, a search with no matches should show an empty state. Verify it with a synthetic search returning zero flights.
- Test observable behavior, including invalid inputs, failures, recovery and regression cases. Identify the defect each test would catch. For fixes, reproduce the failure before the change when safe and confirm the same check passes afterward. If reproduction is unavailable, explain the gap. Avoid assertions tied to implementation details or added solely to raise coverage.
- Check authorization, input validation and sensitive data handling. Keep configuration external, secrets out of artifacts and examples synthetic. For operational changes, address monitoring, rollback and recovery.
- Treat user input, retrieved content and model output as untrusted. Validate tool arguments and enforce permissions and required approvals outside the model. Test that malicious instructions cannot trigger unauthorized actions or disclose another customer’s data. Check both the response and actual side effects using synthetic fixtures.

## Before delivery

Compare the result with the original request and inspect the actual changes. Check that references resolve and that each completion claim has evidence. Report what ran, what failed or was skipped, and the resulting limitations. Distinguish local checks from integration, review and deployment. Never claim an unperformed check passed.
