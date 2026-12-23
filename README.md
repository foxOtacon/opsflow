# OpsFlow

OpsFlow is an incident and workflow management platform for coordinating operational issues and team processes within an organization.

> Project status: repository initialization. Application setup and features will be delivered incrementally in subsequent tasks.

## Planned capabilities

- Incident management
- Workflow management
- Workspace and team management
- Role-based access control (RBAC)
- SLA monitoring
- Activity and audit logs
- Notifications
- Analytics dashboard

## Technology direction

- **Web:** React, TypeScript, Vite, Tailwind CSS, TanStack Query
- **API:** Node.js, NestJS, TypeScript, REST, Prisma ORM
- **Database:** PostgreSQL
- **Infrastructure:** Docker Compose
- **Testing:** Jest, Vitest, Supertest

Implementation will follow the task sequence in the project plan. Technologies listed here are the intended stack; they are not installed or configured yet.

## Repository workflow

- `main` is the stable integration branch.
- Create short-lived branches from `main` using `feature/OPS-<id>-<short-name>`, `fix/OPS-<id>-<short-name>`, or `docs/OPS-<id>-<short-name>`.
- Keep changes focused on one task or concern, and open a pull request to review changes before merging into `main`.
- Prefer squash merges to keep the history readable; protect `main` on GitHub with pull-request review and required checks once CI is available.

## Project structure (planned)

```text
opsflow/
|-- apps/
|   |-- web/
|   `-- api/
|-- packages/
|   `-- shared/
|-- docs/
|-- docker-compose.yml
|-- .gitignore
`-- README.md
```

The application directories will be introduced in their assigned tasks rather than all at once.

## Getting started

No application commands are available yet. Setup instructions will be added with the frontend, backend, and infrastructure tasks.

## License

No license has been selected yet. Add one before accepting external contributions or publishing the project for reuse.
