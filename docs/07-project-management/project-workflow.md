# GitHub Kanban workflow

Use the [Engineering Roadmap](https://github.com/users/PubuduC/projects/2) as the planning record. A blank Status means unclassified. Triage it before counting it as Backlog.

## Project views

- **Engineering Kanban** is a board grouped by Status. Its columns are the workflow stages; separate views for each status are not required.
- **Product Backlog** is a table grouped by Phase.
- **Engineering Roadmap** is a roadmap view.
- **Current Sprint** is a board filtered by `sprint:@current`.
- Language, component, platform and AI views are filtered subsets of the same project items. Keep their filters aligned with existing labels and single-select options. **Architecture & Docs** uses `component:Architecture,Documentation`.

Use the native **Parent issue** relation and sub-issue progress for Epic → Feature → Task hierarchy. Do not add a duplicate Epic field. Use Work Type to identify the item's work form, and Component to identify its primary owner.

| Status | Enter when | Next action |
| --- | --- | --- |
| Backlog | Work is identified | Refine scope and dependencies |
| Ready | [Readiness](definition-of-ready.md) holds | Obtain approval and start |
| In Progress | Approved work begins | Submit deliverable and evidence |
| In Review | Review is requested | Resolve feedback or proceed to Testing |
| Testing | Review permits acceptance checks | Verify completion or return to In Progress |
| Blocked | An impediment stops active or ready work | Record reason, owner, prior status and unblock condition |
| Done | [Completion](definition-of-done.md) is verified | Retain evidence and monitor regressions |

Resume blocked work at the prior stage after rechecking entry conditions. Return to Backlog if the scope needs refinement. Reopen failed acceptance with evidence and reassess readiness. Record documentation validation during Testing for documentation changes.

## Field ownership

The planning lead selects Phase (0–6), Priority, release milestone and Sprint. Apply the following priority rubric to the issue's acceptance outcome and dependencies; phase, age and issue type alone do not determine priority.

| Priority | Assign when | AeroMind example |
| --- | --- | --- |
| P0 — Critical | An active safety, security, legal or data-integrity risk requires immediate action, or a critical outcome has no safe workaround. | A confirmed path allows an unauthorized sensitive action or exposes another tenant's data. |
| P1 — High | The work is required to accept a committed milestone outcome, deliver the initial flight-search journey, or unblock another P1 item. | A service, contract or test needed to run and verify the Phase 1 flight-search journey. |
| P2 — Medium | The work is planned and valuable but does not block an accepted milestone outcome; a safe workaround or later delivery is available. | Portfolio evidence or provider federation beyond the unauthenticated synthetic-data MVP. |
| P3 — Low | The work is an optional enhancement with no current acceptance or risk impact. | A convenience improvement that does not change required behavior or evidence. |

Do not assign P0 merely because work is important or blocks a milestone. Record the concrete risk and absence of a safe workaround. Review priority when scope, dependencies, risk or milestone commitment changes. Keep the reason in the issue or planning discussion when a priority is disputed. Assign Sprint only to committed iteration work. Use Start Date and End Date for agreed scheduling.

The work owner proposes Estimate, Component, Work Type and technical labels, and maintains evidence for Status. Before an item enters Ready, set Phase, Priority, Work Type and Component as required by the Definition of Ready. Assign Phase from the approved roadmap and native parent hierarchy. Triage blank Status values; use Backlog only after confirming the item is valid planned work. Use the primary owning component and label additional technologies. Reviewers confirm completion. Track epics through native sub-issue progress and acceptance evidence.

Keep native parents authoritative. Retain epic milestones and confirm child milestone policy before bulk assignment. Check filters when fields change, particularly Web Portal component and language labels. Agents require explicit approval to edit items, fields or views.
