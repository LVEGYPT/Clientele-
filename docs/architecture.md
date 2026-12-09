# Clientele Architecture

## Product definition

Clientele is a Project Delivery Management System for freelancers. Its central question is:

> What needs to happen next for this project to be delivered successfully, and what could prevent it?

The product helps one freelancer manage clients, agreed scope, project plans, execution, scope changes, delivery risks, and delivery records.

## Approved scope

The first release contains:

1. Project Command Centre
2. Client Brief and Scope Manager
3. Project Planner
4. Execution Workspace
5. Scope Change Control
6. Delivery Health Monitor
7. Delivery Reports and History

The product has one authenticated user role: freelancer. Client records are managed by that freelancer. Clients do not sign in and there is no client portal.

Explicit exclusions: payment processing, subscription management, public marketplace, multiple account roles, AI API calls, and features without a defined delivery purpose.

## Architecture decisions

| Area | Decision |
|---|---|
| Application | Next.js App Router |
| Language | TypeScript |
| UI | React and Tailwind CSS |
| Database | PostgreSQL hosted on Neon |
| ORM and migrations | Drizzle ORM and Drizzle Kit |
| Authentication | Better Auth, email and password |
| Validation | Zod |
| Unit and integration tests | Vitest |
| Browser end-to-end tests | Playwright |
| Source control | GitHub |
| Hosting and deployments | Vercel, linked to the GitHub repository |

This is a modular monolith: one application, one backend, and one relational database. Business rules live in server-side modules and are not embedded only in UI components.

## Runtime boundaries

- Browser components handle presentation and user interaction.
- Server Components load authenticated page data.
- Route Handlers expose the required HTTP API.
- Server-side module functions own business rules and database operations.
- Drizzle owns typed database access and versioned SQL migrations.
- Zod validates untrusted input at API boundaries.
- Better Auth owns authentication and session management.

No browser request may choose or override its owner ID. The server derives the authenticated user ID from the verified session and applies it to every query and mutation.

## Data ownership and isolation

Every business record belongs to one authenticated user, either directly through `owner_id` or through a parent record. Database constraints should reinforce ownership using composite foreign keys wherever a child references a project or client.

Application authorization is mandatory even when database constraints exist. Every endpoint must:
1. Resolve the current session on the server.
2. Reject unauthenticated requests.
3. Scope reads and writes to the authenticated owner.
4. Validate referenced records belong to the same owner and project.
5. Return safe errors without exposing another user's records.

## API boundary

The API uses Next.js Route Handlers. Initial route groups:

- `/api/clients`
- `/api/projects`
- `/api/projects/[id]/brief`
- `/api/projects/[id]/scope`
- `/api/projects/[id]/deliverables`
- `/api/projects/[id]/milestones`
- `/api/projects/[id]/tasks`
- `/api/tasks/[id]/dependencies`
- `/api/projects/[id]/scope-changes`
- `/api/projects/[id]/updates`
- `/api/projects/[id]/health`
- `/api/projects/[id]/report`

Routes should remain thin: authenticate, validate, call a module service, and format the response. Transactional workflows belong in server-side services.

## Transaction boundaries

The following operations must be atomic:

- Approving a scope change, creating the next immutable scope version, updating the project's current scope version, and recording the activity event.
- Completing a deliverable or milestone when dependent records and project health need to be updated together.
- Recording a task completion and its corresponding activity event.
- Deleting a project and its dependent records, if project deletion is implemented.

A failed operation must not leave half-applied business state.

## Delivery health

Health flags are deterministic and explainable. They are derived from stored project dates, task states, dependencies, milestone dates, deliverables, and scope-change decisions. They are not AI predictions.

Each flag must expose the records and rule that caused it. Health calculations should be implemented as pure functions where practical so they can be tested without a database.

## Security baseline

- Server-side session verification on protected routes.
- Owner-scoped queries and composite foreign keys.
- Zod validation for request bodies and route parameters.
- Parameterized SQL through Drizzle.
- No secrets committed to Git.
- Environment variables documented in `.env.example`; real values stay in local or provider secret storage.
- Rate-limit authentication endpoints using the authentication library's supported controls.
- Avoid logging passwords, session tokens, or sensitive client data.
- Immutable scope history and append-only activity history at the application layer.

## Infrastructure and free-tier constraints

- **Hosting:** Vercel. The GitHub repository is linked to the Vercel project `clientele`; pushes to `main` will trigger deployments once application source code exists.
- **Database:** Neon PostgreSQL is the selected database provider. Its free allowance and any card requirement must be rechecked before provisioning.
- **Development environment:** GitHub Codespaces is the preferred browser-based environment if the account's included quota is available. GitHub's browser editor alone cannot run a terminal, install dependencies, execute migrations, or run tests.
- **Cost control:** No paid plan, card-backed service, paid add-on, auto-recharge, or billable usage is approved without explicit user approval.
- **Vercel plan boundary:** The connected Vercel account is on the Hobby plan. Vercel's terms restrict Hobby to personal, non-commercial use, and its fair-use guidance defines commercial use broadly to include deployments intended for financial gain by anyone involved in producing the project. Because Clientele is intended to support freelance opportunities, Hobby eligibility is not established. Keep the Vercel project linked but do not publish a live deployment until the intended use is confirmed eligible or a suitable paid plan is explicitly approved. No paid plan is approved.

## Implementation order

Follow the agreed project sequence without adding features:

1. Architecture, infrastructure, and database
2. Authentication, clients, and projects
3. Briefs, deliverables, and milestones
4. Tasks and dependency engine
5. Scope-change management
6. Delivery health and reporting
7. Testing, security, and debugging
8. UI polish and deployment

A milestone is not complete until its implementation and relevant verification pass.
