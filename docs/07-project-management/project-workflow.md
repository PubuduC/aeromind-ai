# GitHub Kanban workflow

Use the [Engineering Roadmap](https://github.com/users/PubuduC/projects/2) as the planning record. A blank Status means unclassified. Triage it before counting it as Backlog.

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

The planning lead selects Phase (0–6), Priority (P0 critical, P1 high, P2 medium, P3 low), release milestone and Sprint. Reserve P0 for critical blockers. Assign Sprint only to committed iteration work. Use Start Date and End Date for agreed scheduling.

The work owner proposes Estimate, Component, Work Type and technical labels, and maintains evidence for Status. Use the primary owning component and label additional technologies. Reviewers confirm completion. Track epics through native sub-issue progress and acceptance evidence.

Keep native parents authoritative. Retain epic milestones and confirm child milestone policy before bulk assignment. Check filters when fields change, particularly Web Portal component and language labels. Agents require explicit approval to edit items, fields or views.
