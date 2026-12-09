# Clientele Business Rules

## Product boundary

Clientele exists to help a freelancer deliver client projects successfully. Every feature must support planning, execution, scope integrity, risk visibility, or delivery evidence.

No payments, subscriptions, marketplace, client login, multiple user roles, AI calls, or unrelated features.

## Project lifecycle

Allowed project statuses:

- Draft
- Planned
- In progress
- On hold
- Completed
- Cancelled

Status changes must be deliberate and validated on the server. A project cannot be marked Completed unless the completion rules below pass. Cancelled projects remain in history.

## Task lifecycle

Allowed task statuses:

- To do
- In progress
- Completed

Allowed priorities:

- Low
- Medium
- High

A task may move from To do to In progress, or from In progress to Completed, only when all of its prerequisite tasks are Completed. A task with an incomplete prerequisite remains blocked and cannot be treated as ready for execution. Only the authenticated project owner may change task state. Record completion time and an activity event.

## Task dependencies

A task is blocked while any prerequisite task is not Completed.

Before adding dependency A depends on B:
1. Confirm both tasks belong to the same project and owner.
2. Reject A = B.
3. Traverse the prerequisite graph to ensure adding the edge will not create a cycle.
4. Perform validation and insertion transactionally.

The dependency graph must remain a directed acyclic graph (DAG). A blocked task cannot be treated as ready for execution.

## Scope integrity

- The initial agreed scope is stored as immutable scope version 1.
- New requests outside the agreed scope are recorded as scope changes.
- Scope changes begin in Pending status.
- The freelancer records the client's decision; clients do not log in.
- Rejected changes remain visible in history and do not alter the agreed scope.
- Pending changes do not alter the current scope.
- Approved changes create a new immutable scope version and update the project's current scope pointer.
- The approval, version creation, pointer update, and activity event must commit atomically.
- Never edit an older scope version to make it match a later decision.

## Delivery health definitions

Health is computed from project records using deterministic rules. Every flag must include an explanation and point to the records responsible.

- **Overdue:** a task is not Completed and its due date is before the current date.
- **Blocked:** a task has one or more prerequisite tasks that are not Completed.
- **At risk:** a project or milestone deadline is approaching while required work remains outstanding. The exact look-ahead threshold must be a named, centrally configured rule, not duplicated magic numbers.
- **Scope impact:** an approved scope change has altered the agreed work and may affect deliverables, effort, or dates. Show the recorded impact rather than inventing a prediction.
- **Unresolved scope:** one or more scope changes remain Pending.
- **Ready for completion:** all required deliverables are Verified, all required tasks are Completed, and no unresolved blockers remain.

Do not claim a project is behind schedule unless the system has enough planned dates or progress checkpoints to support that conclusion. Do not present arbitrary percentages as predictions.

## Project completion

A project may be explicitly marked Completed only when all of the following are true:

1. Every required deliverable is Verified.
2. Every task in the project is Completed.
3. No unresolved blockers remain.
4. The freelancer explicitly confirms completion.

A progress percentage of 100% does not automatically complete a project. The server must re-check all completion conditions in the same operation that changes the project status.

## Reports

A delivery report may include:
- Project and client identifiers
- Current project status and target delivery date
- Verified deliverables
- Completed and outstanding tasks
- Blocked and overdue work
- Milestone progress
- Scope-change decisions and resulting versions
- Relevant project updates and activity history

Reports must reflect stored records and clearly identify the time at which the report was generated.

## Audit history

Important actions should create activity events, including project creation and status changes, task completion, deliverable verification, scope-change decisions, scope-version creation, milestone completion, and project completion.

Activity events are append-oriented. Corrections should be recorded as new events rather than silently rewriting history.
