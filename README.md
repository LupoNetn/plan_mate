# PlanMate

A work-in-progress project-management app: sign up, create workspaces, and view a workspace dashboard — built as a React + Express + Prisma/PostgreSQL full-stack project.

## Overview

PlanMate explores the core of a team project-management tool. The data model is
`User → Workspace → Project → Task`, with JWT authentication (short-lived access
token + refresh-token cookie) protecting the API. The currently wired-up flow is
authentication and workspace creation/fetching; the dashboard UI exists, but its
charts still render demo data, and project/task management is modelled in the
database without API routes yet (see [Limitations](#limitations--roadmap)).

## Features

Verified in code:

- **Authentication** — sign-up and log-in with bcrypt-hashed passwords
  (`backend/src/controller/user.controller.js`). Log-in returns a 20-minute JWT
  access token and sets a 7-day `httpOnly` refresh-token cookie.
- **Token refresh** — `GET /users/refresh-token` exchanges the refresh cookie
  for a new access token; the frontend Axios interceptor
  (`frontend/src/utils/axios.ts`) retries a failed request once after refreshing,
  queueing concurrent requests behind a single refresh.
- **Workspaces** — authenticated users can create a workspace and fetch one by
  ID, including its nested projects and their tasks
  (`backend/src/controller/workspace.controller.js`).
- **Auth-gated routing** — React Router routes for `/auth` (sign-up),
  `/auth/login`, `/create-workspace`, and `/workspace/:id` (dashboard), with
  Zustand stores (persisted) for auth and workspace state.
- **Dashboard UI** — overview stat cards plus Recharts line/bar charts and a
  task timeline, currently fed by typed demo data in
  `frontend/src/constants/constants.ts`.

## Architecture

```mermaid
flowchart LR
    Browser["React 19 SPA<br/>Vite + React Router + Zustand"]
    API["Express 5 API<br/>routes / controllers / auth middleware"]
    Prisma["Prisma Client 6"]
    DB[("PostgreSQL<br/>User, Workspace, Project, Task")]

    Browser -->|"Axios, Bearer access token<br/>+ refresh cookie"| API
    API --> Prisma
    Prisma --> DB
```

### Auth and request flow

```mermaid
sequenceDiagram
    participant UI as React SPA
    participant API as Express API
    participant DB as PostgreSQL

    UI->>API: POST /users/log-in
    API->>DB: Find user, bcrypt.compare password
    API-->>UI: Access token (20m) + refresh_token cookie (7d, httpOnly)
    UI->>API: GET /workspaces/:id with Bearer token
    API->>API: authMiddleware verifies JWT_ACCESS_SECRET
    API->>DB: Workspace with projects and tasks
    API-->>UI: Workspace JSON
    Note over UI,API: On 401, Axios calls GET /users/refresh-token once and retries
```

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, TypeScript, Vite (rolldown-vite), React Router, Zustand, Axios, Tailwind CSS 4, Recharts, Lucide icons, react-hot-toast |
| Backend | Node.js (ES modules), Express 5, `jsonwebtoken`, `bcryptjs`, `cookie-parser`, CORS |
| Database | PostgreSQL via Prisma 6 (schema + one committed migration) |

`socket.io`, `drizzle-orm`, `@neondatabase/serverless`, and `pg` are listed as
backend dependencies but are not imported anywhere in `backend/src` yet.

## Project Structure

```text
plan_mate/
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma        # User, Workspace, Project, Task models
│   │   └── migrations/          # Committed SQL migration
│   └── src/
│       ├── server.js            # Express app, mounts /users and /workspaces
│       ├── routes/              # users.route.js, workspaces.route.js
│       ├── controller/          # user + workspace controllers
│       ├── middlewares/         # JWT auth middleware
│       ├── db/db.js             # PrismaClient instance
│       ├── utils/utils.js       # Access/refresh token signing
│       └── generated/           # Generated Prisma client (committed)
└── frontend/
    └── src/
        ├── App.tsx              # Route definitions
        ├── pages/               # Dashboard, CreateWorkspace, + stub pages
        ├── components/          # Layout, sidebar, navbar, charts, auth forms
        ├── services/            # authService, workspaceService API calls
        ├── stores/              # Zustand auth/workspace stores (persisted)
        ├── hooks/               # useAuth, useWorkspace
        └── utils/axios.ts       # Axios instance + refresh interceptor
```

## Getting Started

Prerequisites: Node.js and a PostgreSQL database.

### 1. Backend

Create `backend/.env` (names only — supply your own values):

```dotenv
DATABASE_URL=
PORT=8080
JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=
```

> `PORT=8080` matters locally: the frontend's Axios `baseURL` is hard-coded to
> `http://localhost:8080`, while the backend defaults to port 3000. CORS is
> configured for the Vite dev origin `http://localhost:5173`.

```bash
cd backend
npm install
npx prisma generate
npx prisma migrate deploy   # applies the committed migration
npm run dev                 # nodemon + tsx src/server.js
```

### 2. Frontend

```bash
cd frontend
npm install
npm run dev                 # Vite dev server
```

Other scripts: `npm run build` and `npm run lint` in `frontend/`; the backend
also defines `build`/`start`, but development currently runs the JavaScript
source directly via `tsx`.

## API

Base URL (local): `http://localhost:8080`

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/users/sign-up` | No | Create a user (`name`, `username`, `email`, `password`) |
| `POST` | `/users/log-in` | No | Log in; returns access token, sets refresh cookie |
| `GET` | `/users/refresh-token` | Refresh cookie | Issue a new access token |
| `GET` | `/users/validate-me` | Bearer token | Return the current user |
| `POST` | `/workspaces/` | Bearer token | Create a workspace (`name`, optional `description`) |
| `GET` | `/workspaces/` | Bearer token | List the caller's workspaces |
| `GET` | `/workspaces/:id` | Bearer token | Fetch a workspace with projects and tasks |

## Data Model

- **User** — unique `username`/`email`, hashed `password`, `role` (`ADMIN`/`USER`)
- **Workspace** — owned by a user, contains many projects
- **Project** — belongs to a workspace and an owner, contains many tasks
- **Task** — belongs to a project, optional assignee and deadline, `completed` flag

## Design Decisions

- **Split tokens:** a 20-minute access token kept by the SPA plus a 7-day
  `httpOnly`, `sameSite=strict` refresh cookie, so a stolen access token has a
  short window and the refresh token is not readable from JavaScript.
- **Single-flight refresh on the client:** the Axios interceptor ensures only
  one refresh request runs at a time and replays queued requests with the new
  token, avoiding refresh storms when several calls fail together.
- **Relational model first:** projects and tasks are fully modelled in Prisma
  (with relations and cascade-friendly foreign keys) before their endpoints
  exist, so the API can grow without a schema redesign.

## Testing

There is no automated test suite yet: the backend `test` script is the npm
placeholder that exits with an error, and the frontend has no test script.
Available checks are `npm run lint` and `npm run build` in `frontend/`.

## Limitations / Roadmap

Honest current state:

- **No project/task API yet** — the models exist and are returned nested inside
  a workspace, but there are no create/update/delete routes for them.
- **Dashboard data is demo data** — stats and charts come from
  `frontend/src/constants/constants.ts`, not from the API.
- **Stub pages** — `MyTasks`, `Inbox`, `Analytics`, and `AssignedToMe` are
  placeholder components; their routes are commented out in `App.tsx`, and some
  sidebar links (projects, team, settings, analytics) point at unrouted paths.
- **Known rough edges to fix:** `GET /workspaces/` queries by a field that does
  not match the schema (`userId` vs `ownerId`), fetching a workspace by ID does
  not check ownership, log-in dereferences the user before the null check, and
  `/users/validate-me` returns the full user record.
- The generated Prisma client (including a Windows query-engine binary) is
  committed under `backend/src/generated/`; it should be regenerated per
  platform with `npx prisma generate` rather than relied on as-is.
- Next steps: project/task CRUD, wiring the dashboard to real data, workspace
  membership/invites, and tests for the auth flow.
