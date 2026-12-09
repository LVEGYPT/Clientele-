# Clientele Database Design

## Design goals

- PostgreSQL relational integrity.
- Explicit ownership and project boundaries.
- Immutable scope versions.
- Auditable decisions and activity.
- Transactional updates for multi-record business operations.
- No cross-user references.
- No premature tables or fields for excluded features.

## Authentication tables

Better Auth manages its required authentication tables through its supported Drizzle adapter and generated schema. Expected core records include:

- `user`
- `session`
- `account`
- `verification`

The authenticated user's Better Auth user ID is the owner identifier for Clientele business data. Do not create a second, competing user identity table.

## Business tables

### clients

One freelancer can manage multiple client records.

- `id` UUID primary key
- `owner_id` text, required, references Better Auth user
- `name` text, required
- `company_name` text, optional
- `email` text, optional
- `phone` text, optional
- `notes` text, optional
- `created_at`, `updated_at` timestamptz

Unique key: `(id, owner_id)`, used by ownership-safe composite foreign keys.

### projects

- `id` UUID primary key
- `owner_id` text, required
- `client_id` UUID, required
- `name` text, required
- `description` text, optional
- `status` text, constrained to Draft, Planned, In progress, On hold, Completed, Cancelled
- `start_date` date, optional
- `target_delivery_date` date, optional
- `completed_at` timestamptz, optional
- `current_scope_version_id` UUID, nullable during initial creation
- `created_at`, `updated_at` timestamptz

Constraints:
- Unique `(id, owner_id)`.
- Composite foreign key `(client_id, owner_id)` to `clients(id, owner_id)`.
- Target date cannot be earlier than start date when both are present.

### project_briefs

One current brief record per project. The accepted baseline scope is separately captured in scope version 1.

- `id` UUID primary key
- `project_id` UUID, required
- `owner_id` text, required
- `objectives` text, required
- `background` text, optional
- `requirements` JSONB, required, default empty array
- `acceptance_summary` text, optional
- `created_at`, `updated_at` timestamptz

Unique constraint: `(project_id, owner_id)`. Composite project ownership foreign key.

### scope_versions

Immutable snapshots of the agreed project scope.

- `id` UUID primary key
- `project_id` UUID, required
- `owner_id` text, required
- `version_number` integer, required
- `source_scope_change_id` UUID, nullable for the initial baseline
- `scope_snapshot` JSONB, required
- `change_summary` text, optional
- `created_at` timestamptz

Constraints:
- Unique `(project_id, owner_id, version_number)`.
- Composite project ownership foreign key.
- Once created, a scope version must not be updated or deleted through application operations.
- Add a unique key on `(id, project_id, owner_id)` to support ownership-safe references.
- The project's `current_scope_version_id` must reference a scope version belonging to the same project and owner. Implement this as a composite foreign key on `(current_scope_version_id, id, owner_id)` after both tables exist; the pointer is nullable while the project and baseline version are created.

The initial accepted scope is version 1. Later approved scope changes create version 2, 3, and so on. Never overwrite the original baseline.

### deliverables

- `id` UUID primary key
- `project_id` UUID, required
- `owner_id` text, required
- `title` text, required
- `description` text, optional
- `acceptance_criteria` text, optional
- `required` boolean, required, default true
- `status` text, constrained to Pending, In progress, Completed, Verified
- `verified_at` timestamptz, optional
- `created_at`, `updated_at` timestamptz

Composite project ownership foreign key.

### milestones

- `id` UUID primary key
- `project_id` UUID, required
- `owner_id` text, required
- `title` text, required
- `description` text, optional
- `due_date` date, optional
- `status` text, constrained to Not started, In progress, Completed
- `completed_at` timestamptz, optional
- `created_at`, `updated_at` timestamptz

Unique key `(id, project_id, owner_id)` supports safe task-to-milestone references. Composite project ownership foreign key.

### tasks

- `id` UUID primary key
- `project_id` UUID, required
- `owner_id` text, required
- `milestone_id` UUID, optional
- `title` text, required
- `description` text, optional
- `status` text, constrained to To do, In progress, Completed
- `priority` text, constrained to Low, Medium, High
- `due_date` date, optional
- `completed_at` timestamptz, optional
- `created_at`, `updated_at` timestamptz

Unique key `(id, project_id, owner_id)`. Composite project ownership foreign key. If `milestone_id` is present, composite foreign key `(milestone_id, project_id, owner_id)` must match a milestone in the same project.

### task_dependencies

A directed edge from a task to one prerequisite task.

- `id` UUID primary key
- `project_id` UUID, required
- `owner_id` text, required
- `task_id` UUID, required
- `depends_on_task_id` UUID, required
- `created_at` timestamptz

Constraints:
- Unique `(task_id, depends_on_task_id)`.
- `task_id` must differ from `depends_on_task_id`.
- Both composite task foreign keys must resolve to tasks in the same project and owner.
- Circular dependency prevention is a server-side transactional validation using a recursive graph traversal before inserting an edge. The database self-reference check alone is not enough.

### scope_changes

A request to change agreed scope, including its decision record.

- `id` UUID primary key
- `project_id` UUID, required
- `owner_id` text, required
- `requested_by` text, optional descriptive value (for example, client or freelancer)
- `title` text, required
- `description` text, required
- `reason` text, optional
- `affected_deliverables` JSONB, required, default empty array
- `estimated_effort` text, optional
- `deadline_impact_days` integer, optional
- `decision_status` text, constrained to Pending, Approved, Rejected
- `decision_notes` text, optional
- `decided_at` timestamptz, optional
- `resulting_scope_version_id` UUID, nullable until approved
- `created_at`, `updated_at` timestamptz

Composite project ownership foreign key. An approved request must point to the new scope version created for it. Approval, version creation, current-version pointer update, and activity recording happen in one transaction.

### project_updates

Freelancer-authored progress notes.

- `id` UUID primary key
- `project_id` UUID, required
- `owner_id` text, required
- `title` text, optional
- `body` text, required
- `created_at` timestamptz

Composite project ownership foreign key.

### activity_events

Append-oriented history of important actions.

- `id` UUID primary key
- `project_id` UUID, required
- `owner_id` text, required
- `event_type` text, required
- `summary` text, required
- `entity_type` text, optional
- `entity_id` UUID, optional
- `metadata` JSONB, required, default empty object
- `created_at` timestamptz

Composite project ownership foreign key. Events are not edited or deleted through normal application flows.

## Relationship overview

- One user owns many clients and projects.
- One client can be linked to many projects.
- One project has one brief and many scope versions.
- One project has many deliverables, milestones, tasks, scope changes, updates, and activity events.
- One milestone can contain many tasks.
- Tasks can depend on other tasks through task_dependencies.
- One approved scope change creates one resulting scope version.

## Indexes

Create indexes for:
- `clients(owner_id, name)`
- `projects(owner_id, status)`
- `projects(owner_id, target_delivery_date)`
- `projects(client_id, owner_id)`
- `deliverables(project_id, owner_id, status)`
- `milestones(project_id, owner_id, due_date)`
- `tasks(project_id, owner_id, status)`
- `tasks(project_id, owner_id, due_date)`
- `task_dependencies(task_id)`
- `task_dependencies(depends_on_task_id)`
- `scope_changes(project_id, owner_id, decision_status)`
- `project_updates(project_id, owner_id, created_at)`
- `activity_events(project_id, owner_id, created_at)`

## Deletion policy

Do not cascade-delete scope versions or activity history. Prefer an explicit project deletion service that checks dependencies and applies a documented retention policy. Client deletion must be blocked while projects reference that client, unless the user first reassigns or removes those projects through a deliberate flow.

## Migration strategy

- Use Drizzle schema definitions as the source of truth.
- Generate versioned SQL migrations with Drizzle Kit.
- Review generated SQL before applying it.
- Never use schema push as the production migration strategy.
- Keep Better Auth's generated schema in the same migration workflow.
- Apply migrations to a development database first and verify the resulting constraints and indexes.
