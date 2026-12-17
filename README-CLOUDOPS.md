# CloudOps Hub

CloudOps Hub is a lightweight workspace for coordinating cloud engineering work: track operational tasks, service changes, deployment follow-ups and incident-response work across teams.

This assessment project is adapted from the author's existing [TeamSync](https://github.com/pmjp1509/TeamSync) MERN/TypeScript codebase. The existing workspace, project, task, membership, authentication and analytics foundation is retained; the product framing and operational workflow are being tailored for cloud/DevOps teams.

## Problem

Operational work is often spread across chats, spreadsheets and disconnected tickets. CloudOps Hub gives a team one workspace to organise services/projects, assign work, track priorities and statuses, and review delivery progress.

## Existing application capabilities

The inherited codebase documents and implements the following foundations:
- Email/password authentication and Google OAuth configuration
- Multi-workspace collaboration and role-based permissions
- Project and task CRUD with status, priority, assignee and due date
- Task filtering, keyword search and pagination
- Workspace membership and invitations
- Dashboard analytics
- MongoDB persistence through Mongoose
- Request validation with Zod
- React + TypeScript + Vite frontend

## Technology stack

- MongoDB and Mongoose
- Node.js and Express
- React, TypeScript and Vite
- Tailwind CSS and shadcn/ui
- Zod validation
- TanStack Query, Axios
- Cookie-based sessions and Passport authentication

## Architecture

```text
client/   React + TypeScript + Vite application
   |
   | HTTP API (Axios, cookie credentials)
   v
backend/  Express + TypeScript API
   |
   | Mongoose models / services
   v
MongoDB   users, workspaces, memberships, projects, tasks
```

Backend code is organised into routes, controllers, services, models, validation schemas, middleware and configuration. The frontend uses page, route, component, hook and context modules.

## Setup

### Prerequisites
- Node.js (use an active LTS release)
- MongoDB Atlas database or local MongoDB instance
- npm

### Backend
1. Open a terminal in `backend/`.
2. Install packages: `npm install`.
3. Copy `.env.example` to `.env` and set:
   - `PORT=8000`
   - `NODE_ENV=development`
   - `MONGO_URI=<your MongoDB connection string>`
   - `SESSION_SECRET=<a long random secret>`
   - `FRONTEND_ORIGIN=http://localhost:3000`
   - Google OAuth values only when using Google sign-in.
4. Start the API: `npm run dev`.

### Frontend
1. Open a second terminal in `client/`.
2. Install packages: `npm install`.
3. Copy `.env.example` to `.env` and configure `VITE_API_BASE_URL` if required by the client configuration.
4. Start Vite: `npm run dev`.

Use the local URL printed by Vite. The backend health endpoint is `http://localhost:8000/health`.

## Build and lint checks

From `client/`:
```bash
npm run build
npm run lint
```

From `backend/`:
```bash
npm run build
```

## Verification checklist

Run these checks with your own MongoDB database and credentials before demonstrating the application:
- [ ] Backend health endpoint responds successfully
- [ ] User can register and sign in
- [ ] User can create a workspace
- [ ] User can create a project
- [ ] User can create, update, filter and delete a task
- [ ] Role restrictions are enforced for workspace operations
- [ ] Refreshing the browser preserves the expected session state
- [ ] Client production build and lint pass
- [ ] Backend TypeScript build passes

Do not mark a check complete until you have run it.

## Code0 AI development experience

The assessment requires use of the Code0 VS Code extension. Record the real work performed below as you complete it. Do not list a task as completed until it has been performed and independently verified.

| Activity | Code0 assistance | Independent verification / outcome |
|---|---|---|
| Codebase understanding | Ask Code0 to map the React routes, Express API, Mongoose models and request lifecycle. | Inspect the referenced files and confirm the request flow. Record the actual findings. |
| Backend review | Ask Code0 to review an existing API flow for validation, errors and authorization. | Exercise valid and invalid requests and record observed HTTP responses. |
| Frontend review | Ask Code0 to trace a UI action through its React Query hook and API client. | Perform the action in the browser and confirm the persisted result. |
| Debugging | Ask Code0 to diagnose a reproducible issue and propose a minimal fix. | Reproduce before/after and run relevant build/lint checks. |
| Testing | Ask Code0 to suggest tests for task CRUD and permission checks. | Run the tests and record the actual result. |

### Code0 evidence log

For each activity, capture:
- The prompt submitted to Code0
- Files or functions it suggested changing
- What you accepted, rejected or modified
- The command or manual test used to verify it
- The actual result

## Known limitations

- Google OAuth requires credentials and callback URLs configured in Google Cloud Console.
- A live demo requires separately deployed frontend, backend and database services.
- Feature availability and runtime behaviour must be validated with a configured MongoDB database; this repository page alone is not evidence of a successful local or production run.
- This assessment branch initially retains the TeamSync domain model (workspaces, projects and tasks). Any incident-specific model or workflow extension should be described only after it is implemented and tested.

## Attribution

CloudOps Hub is adapted from the author's existing TeamSync project. The original source history and implementation are available at https://github.com/pmjp1509/TeamSync. Existing code and dependencies retain their original licenses and notices.

## AI usage note

Code0 is used as a development assistant. The author is responsible for reviewing generated suggestions, understanding the implementation, running tests and validating the final behaviour.
