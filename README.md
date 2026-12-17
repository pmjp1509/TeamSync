# OpsHarbor — Cloud Operations Workspace

OpsHarbor is a MERN-stack workspace for engineering and DevOps teams to coordinate cloud-service operations. Teams can register the services they own, then record and track incidents, deployments, maintenance activities and service changes across Development, Staging and Production environments.

> **Project origin:** OpsHarbor is an assessment-focused adaptation of the author's existing [TeamSync](https://github.com/pmjp1509/TeamSync) application. It reuses the existing authentication, workspace collaboration, membership, permissions and service/project foundation, while extending the operational work-item model, APIs, forms, filters and product presentation for cloud operations.

## Problem

Operational work is often scattered across chat messages, spreadsheets and separate ticket queues. It becomes difficult to answer basic questions: Which service is affected? Is Production involved? How urgent is the work? Who owns it? Is it still open?

OpsHarbor provides a shared workspace to register services and track operational work with a consistent set of fields.

## Features

- **Authentication:** email/password registration and login, with optional Google OAuth configuration.
- **Team workspaces:** create workspaces, invite members and manage roles/permissions.
- **Service catalogue:** register services within a workspace. This reuses the existing Project entity internally.
- **Operational work items:** create, view, edit, search and delete work records linked to a service.
- **Work types:** Incident, Deployment, Maintenance and Change.
- **Environments:** Development, Staging and Production.
- **Priorities:** Critical, High, Medium and Low.
- **Lifecycle:** Backlog, To Do, In Progress, In Review and Done.
- **Ownership:** assign work to a workspace member and set a due date.
- **Filtering:** combine keyword search with status, priority, environment, work type, service and assignee filters.
- **Operations dashboard:** view total, overdue and completed work, plus recent services and work items.
- **Validation and permissions:** Zod request schemas, Mongoose enum constraints and the existing workspace permission checks.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Data fetching | TanStack Query, Axios |
| Forms and validation | React Hook Form, Zod |
| Backend | Node.js, Express, TypeScript |
| Database | MongoDB, Mongoose |
| Authentication | Passport, cookie-session, bcrypt |
| Quality checks | TypeScript build, ESLint, GitHub Actions |
| Required AI development tool | Code0 VS Code extension |

## Architecture

```text
React + TypeScript + Vite (client/)
              |
              | Axios / REST API / session cookie
              v
Node.js + Express + TypeScript (backend/)
  Routes -> Controllers -> Zod validation -> Services
              |
              | Mongoose ODM
              v
MongoDB
  Users | Workspaces | Members | Services/Projects | Work Items
```

Backend responsibilities are separated into routes, controllers, validation schemas, services, models, configuration and middleware. The React application uses page-level routes, reusable components, hooks, API functions and React Query for server state.

### Work-item data model

| Field | Allowed values |
|---|---|
| `workType` | `INCIDENT`, `DEPLOYMENT`, `MAINTENANCE`, `CHANGE` |
| `environment` | `DEVELOPMENT`, `STAGING`, `PRODUCTION` |
| `priority` | `CRITICAL`, `HIGH`, `MEDIUM`, `LOW` |
| `status` | `BACKLOG`, `TODO`, `IN_PROGRESS`, `IN_REVIEW`, `DONE` |

For API requests that omit the new fields, the server applies Development and Incident defaults. The frontend also includes fallbacks when displaying older records that do not yet contain the new properties.

## Repository structure

```text
backend/
  src/
    config/          App, database and Passport configuration
    controllers/     HTTP request handlers
    enums/           Domain enums
    middlewares/     Authentication and error handling
    models/          Mongoose models
    routes/          Express routes
    services/        Business logic and database operations
    validation/      Zod request schemas
client/
  src/
    components/      Shared UI and operational workflows
    constant/        Domain enums and permissions
    hooks/            API and UI hooks
    lib/              Axios client and API functions
    page/             Route-level pages
    types/            API and domain types
.github/workflows/   CI build and lint checks
CODE0-LOG.md         Code0 usage evidence template
```

## Requirements

- Node.js 22 LTS or newer
- npm
- MongoDB Atlas or a local MongoDB instance
- Git

## Run locally

### 1. Clone the repository

After the public submission repository has been created:

```bash
git clone https://github.com/pmjp1509/OpsHarbor.git
cd OpsHarbor
```

### 2. Configure and start the backend

```bash
cd backend
npm install
```

Copy `.env.example` to `.env` and set your own values:

```env
PORT=8000
NODE_ENV=development
MONGO_URI=mongodb+srv://<username>:<password>@<cluster-url>.mongodb.net/opsharbor
SESSION_SECRET=replace-with-a-long-random-secret
SESSION_EXPIRES_IN=1d
FRONTEND_ORIGIN=http://localhost:5173
```

Google OAuth variables are optional for email/password authentication. Configure them only when you have created a Google OAuth client and set its callback URLs.

Start the API:

```bash
npm run dev
```

The backend listens on port 8000. Its health endpoint is `http://localhost:8000/health`.

### 3. Configure and start the frontend

Open another terminal from the repository root:

```bash
cd client
npm install
```

Copy `.env.example` to `.env`:

```env
VITE_API_BASE_URL=http://localhost:8000/api
```

Start the frontend:

```bash
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

## Build and lint

Run each command from its corresponding folder:

```bash
# backend/
npm run build

# client/
npm run lint
npm run build
```

The GitHub Actions workflow runs backend TypeScript compilation and frontend lint/build checks on pushes to the assessment branch and on pull requests targeting main. A successful workflow run is the evidence that those automated checks passed for the commit.

## Main API workflow

The application uses authenticated REST endpoints. The operational work-item endpoints are:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/task/project/:projectId/workspace/:workspaceId/create` | Create an operational work item |
| PUT | `/api/task/:id/project/:projectId/workspace/:workspaceId/update` | Update an operational work item |
| GET | `/api/task/workspace/:workspaceId/all` | List and filter work items |
| GET | `/api/task/:id/project/:projectId/workspace/:workspaceId` | Fetch one work item |
| DELETE | `/api/task/:id/workspace/:workspaceId/delete` | Delete a work item |

The list endpoint supports `keyword`, `projectId`, `status`, `priority`, `assignedTo`, `dueDate`, `environment`, `workType`, `pageNumber` and `pageSize`. Comma-separated values are supported for multi-value filters such as status, priority, environment and work type. Authentication and workspace role checks are applied by the existing API middleware/controllers.

## Verification checklist

Run these checks against your own MongoDB database before submitting:

- [ ] Register an account and sign in.
- [ ] Create a workspace and register a service.
- [ ] Create an Incident in Production with Critical priority.
- [ ] Create a Deployment and a Maintenance work item in Development or Staging.
- [ ] Edit a work item and change its environment, type, assignee, priority and status.
- [ ] Reload the application and confirm the edited values persisted.
- [ ] Search by title and filter by environment, work type, priority and status.
- [ ] Confirm a user without the required workspace permission cannot perform a restricted action.
- [ ] Submit an invalid form value and an invalid enum in an API request; confirm validation errors are returned.
- [ ] Run the backend build, frontend lint and frontend build commands.
- [ ] Capture screenshots of the operations dashboard, operational work list/filters and create/edit form.

**Testing disclosure:** This README does not claim that the manual checklist has already been completed. Tick items only after you run the checks and observe the results. The CI workflow is configured, but its pass/fail result must be checked on GitHub after the branch is pushed.

## Screenshots and demonstration

Add real screenshots after running the project. Recommended files:

- `docs/screenshots/dashboard.png`
- `docs/screenshots/work-items.png`
- `docs/screenshots/create-work-item.png`

Embed them here once captured, or add a short screen recording link. Do not submit placeholder images as evidence of a working application.

## Code0 AI development experience (Frigga Cloud requirement)

The assessment requires use of the [Code0 VS Code extension](https://marketplace.visualstudio.com/items?itemName=frigga.code0). The repository includes [CODE0-LOG.md](./CODE0-LOG.md) to record 3–5 real development activities. The prompts below are activities to perform in Code0, not claims that Code0 has already performed them:

1. **Codebase understanding:** ask Code0 to trace a work-item request from the React form through the API helper, Express route/controller, Zod schema, service and Mongoose model. Verify the file references and request/response shape yourself.
2. **Database integration:** ask Code0 to review the `environment` and `workType` fields, Mongoose enum constraints and defaults. Check the stored document and older records independently.
3. **API validation and filtering:** ask Code0 to review invalid enum handling and the comma-separated environment/work-type filters. Verify with real API calls and database results.
4. **Frontend workflow:** ask Code0 to review the create/edit forms and table filters. Create a record, edit it, reload and confirm that the values persisted.
5. **Debugging/testing:** give Code0 a reproducible bug from your local run and ask for the smallest safe fix or a regression test. Reproduce the issue before and after the fix and record the exact command/test output.

For each activity, record the actual prompt, what Code0 suggested, what you accepted or changed, how you independently verified it and the actual outcome. Do not claim an activity was completed unless you performed it using Code0.

## Known limitations

- OpsHarbor is an assessment-sized operations workspace, not a complete SRE/incident response suite. It does not include on-call schedules, paging integrations, automatic infrastructure monitoring or a full SLA engine.
- Service records reuse the existing Project model and route structure internally; some API and source identifiers therefore retain the original project terminology.
- Work-item lifecycle uses the inherited task statuses. A dedicated incident postmortem and audit/activity timeline have not been added.
- Google OAuth requires valid provider credentials and callback URLs. Email/password authentication can be used without Google OAuth.
- A live demo requires a separately configured backend, frontend and MongoDB deployment. Add public demo URLs only after verifying they work.
- The inherited dependency lockfiles reported npm audit findings during CI installation. Review `npm audit` in each app before production use; avoid applying `npm audit fix --force` without checking for breaking changes.

## Security

- Never commit `.env`, MongoDB credentials, session secrets or OAuth secrets.
- Use a dedicated assessment database and a strong random session secret.
- Review the repository history and files for secrets before making the new submission repository public.

## Attribution and licensing

OpsHarbor adapts the author's existing [TeamSync repository](https://github.com/pmjp1509/TeamSync). The assessment-specific work is recorded in the OpsHarbor commits. Preserve any applicable notices for third-party libraries and assets. Check the source repository's licensing status before adding or claiming an open-source license.
