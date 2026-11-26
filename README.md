# Socket Talk

A full-stack, real-time messaging web application built with TypeScript, React, Express, PostgreSQL, Prisma, and WebSockets (`ws`). Supports direct messages, public group chats, personal saved messages, GitHub OAuth 2.0, instant guest access, cursor-based message pagination, read receipts, and end-to-end type safety via a shared workspace package.

**Live App:** [Socket Talk](https://socket-talk-mm.vercel.app/)

![Socket Talk Home Page](docs/home.png)

---

## Features

- **Real-Time WebSocket Communication**
  - Authenticated WebSocket upgrades at `/ws` using HTTP-only session cookies.
  - Supports multiple concurrent connections/tabs per user, 30s/60s ping-pong heartbeats, and automatic client reconnection.
  - Typed server `EventBus` pushing `new_message`, `message_read`, and `new_dm` events in real time.
  - Live online presence indicators for direct message contacts and real-time unread message counters.

- **End-to-End Shared Types & Validation (`@socket-talk/shared`)**
  - Single source of truth for REST endpoint contracts (`Endpoints`), WebSocket payloads (`ServerMessage`), response types, and Zod v4 request/query/param schemas.
  - Compile-time type safety across the frontend `api()` fetch wrapper and backend `Controller<Path, Method>` handlers.

- **Authentication & Sessions**
  - **Email / Username & Password** signup and login with `bcryptjs` password hashing.
  - **GitHub OAuth 2.0** sign-in with CSRF `oauth-state` verification and a prefilled pending-signup step stored in a signed cookie (`github-pending-signup`) so new users can customize their handle and display name.
  - **Instant Guest Login** (`Continue as Guest`) for one-click access with an auto-generated guest account.
  - **HTTP-only Database Sessions** persisted in PostgreSQL (`Session` table, 7-day expiration).

- **Direct Messages, Public Groups & Saved Messages**
  - **Direct Messages (`DIRECT`)**: Canonical participant ordering prevents duplicate DM threads; lazily creates the conversation on the first message and notifies both users over WebSocket.
  - **Public Groups (`GROUP`)**: Discover and search public groups, create new groups, join or leave communities, and inspect group info and member lists. Every new account automatically joins the `GLOBAL` group.
  - **Saved Messages (`SELF`)**: A private self-chat created for every user to store personal notes, links, and messages.

- **Cursor-Based Bidirectional Message Pagination**
  - Messages use a per-conversation monotonic `sequenceNumber` (`50` messages per page).
  - Opening a chat loads messages centered around the user's `lastReadMessage` (or the latest page if none).
  - Supports `before`, `after`, and `around` sequence cursors, preserving scroll position when loading older messages and buffering incoming WebSocket messages until caught up to the latest page.

- **Read Receipts & Delivery Status**
  - `IntersectionObserver` tracks visible messages and debounces mark-as-read requests (`POST /conversations/:conversationId/read`) to move `lastReadMessageId` forward monotonically.
  - Displays Sent (`✓`) and Read (`✓✓`) status indicators for both DMs and group chats (`Read by some` / `Read by everyone`).

- **Avatar & Group Image Uploads**
  - Upload profile avatars (`PATCH /users/me/avatar`) and group images (`PATCH /groups/:conversationId/group-image`, group creator only).
  - Validated and limited to 2 MB via `multer`, resized/converted to `256×256` WebP via `sharp`, and stored in **Supabase Storage** (`avatars` and `group-images` buckets) with automatic cleanup of replaced images and color-coded fallback initials.

- **Search & Discovery**
  - Prefix-prioritized search for users (`/users?q=...`) and groups (`/groups?q=...`), plus instant client-side conversation filtering.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, TypeScript, React Router v7, Vite 8, CSS |
| **Backend** | Node.js (ESM), Express 5, TypeScript, `ws`, Zod 4, `bcryptjs`, `multer`, `sharp` |
| **Database & ORM** | PostgreSQL, Prisma 7 (`@prisma/adapter-pg`) |
| **Storage & Auth** | Supabase Storage (`@supabase/supabase-js`), GitHub OAuth 2.0, HTTP-only session cookies |
| **Shared & Tooling** | npm workspaces (`@socket-talk/shared`), `type-fest`, `tsx` |

---

## Deployment

| Service | Platform | Notes |
| --- | --- | --- |
| **Frontend** | Vercel | SPA routing configured via `client/vercel.json` |
| **Backend (API & WebSocket)** | Railway | Serves Express REST API and `ws` upgrades (`SameSite=None; Secure` cookies in production) |
| **Database** | Neon | Managed PostgreSQL connected via Prisma (`@prisma/adapter-pg`) |
| **Object Storage** | Supabase Storage | Hosts processed WebP user avatars and group images |

---

## Project Structure

```text
socket-talk/
├── api/                     # Express REST API, WebSocket server, and Prisma schema
│   ├── lib/                 # Prisma & Supabase clients
│   ├── prisma/              # Schema and PostgreSQL migrations
│   └── src/
│       ├── controllers/     # Typed route handlers
│       ├── db/              # Database seed script (creates initial user & GLOBAL group)
│       ├── mappers/         # Response DTO mappers
│       ├── middlewares/     # Auth, Zod validation, and Multer image upload middlewares
│       ├── routes/          # Express routers
│       ├── services/        # Business logic (auth, conversations, messages, users, images)
│       ├── utils/           # Typed controller wrapper, transactions, error classes
│       ├── eventBus.ts      # Typed internal event emitter bridging services and WebSockets
│       ├── index.ts         # HTTP server entry point
│       └── websocket.ts     # ws upgrade handler, heartbeats, and conversation broadcasts
├── client/                  # React + Vite SPA
│   └── src/
│       ├── api/             # Typed fetch client and WebSocket manager
│       ├── auth/            # AuthContext & session bootstrap
│       ├── components/      # Avatar, BrandLogo, ChatPane, ConversationList, LoadingScreen
│       ├── pages/           # Home, Landing, Login, Signup, GitHub Pending Signup, Profile Avatar, Users, Groups, Create Group, Group Info
│       └── routes/          # AuthRoute & ProtectedRoute guards
├── shared/                  # @socket-talk/shared workspace package
│   └── src/
│       ├── schemas/         # Zod validation schemas shared between client and server
│       ├── types/           # Request/response TypeScript types
│       ├── websocket/       # ServerMessage union types
│       └── endpoints.ts     # Typed API endpoint map
└── docs/                    # Project screenshots & assets
```

---

## Getting Started (Local Development)

### Prerequisites

- **Node.js** v22+ and **npm**
- **PostgreSQL** database
- **Supabase** project with public storage buckets named `avatars` and `group-images` (for image uploads)
- **GitHub OAuth App** (optional, required only if testing GitHub OAuth login)

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/mahmoudmerghani/socket-talk
cd socket-talk
npm install
```

### 2. Build the Shared Package

Both `api` and `client` import from `@socket-talk/shared`, so build it first:

```bash
npm run build --workspace=shared
```

### 3. Configure Environment Variables

#### Backend (`api/.env`)

Copy `api/.env.example` to `api/.env` and fill in your credentials:

```env
# Server
PORT=8080

# Database
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE?schema=public"

# Authentication / sessions
COOKIE_SECRET=your-random-secret

# URLs
API_URL=http://localhost:8080
CLIENT_URL=http://localhost:5173

# GitHub OAuth
GITHUB_CLIENT_ID=your-github-client-id
GITHUB_CLIENT_SECRET=your-github-client-secret

# Supabase
SUPABASE_PROJECT_URL=https://your-project.supabase.co
SUPABASE_KEY=your-supabase-key
```

> If using GitHub OAuth locally, set your GitHub OAuth App callback URL to `http://localhost:8080/auth/github/callback`.

#### Frontend (`client/.env`)

Create `client/.env` with the API and WebSocket URLs:

```env
VITE_API_URL=http://localhost:8080
VITE_WS_URL=ws://localhost:8080/ws
```

### 4. Run Database Migrations & Seed the `GLOBAL` Group

Generate the Prisma client and apply migrations:

```bash
cd api
npx prisma migrate dev
npx prisma generate
```

Every newly registered user is automatically added to the `GLOBAL` group. Run the seed script once from `api/` to create an initial admin/seed user and the `GLOBAL` group (in non-production mode, this also seeds 200 sample messages in `GLOBAL` for testing pagination):

```bash
npx tsx --env-file=.env src/db/seed.ts <username> "<Display Name>" <password>
```

### 5. Start Development Servers

Run the API and client in separate terminals from the repository root:

```bash
# Terminal 1 — Backend (Express + WebSocket)
npm run dev --workspace=api

# Terminal 2 — Frontend (Vite)
npm run dev --workspace=client
```

Open `http://localhost:5173` in your browser.

---

## Scripts

From the repository root (`package.json`):

| Script | Description |
| --- | --- |
| `npm run build:api` | Builds `@socket-talk/shared`, generates Prisma client, runs `prisma migrate dev`, and compiles `api` |
| `npm run build:prod:api` | Builds `@socket-talk/shared`, generates Prisma client, and compiles `api` for production |
| `npm run start:api` | Starts the compiled API server (`api/dist/src/index.js`) |
| `npm run start:prod:api` | Deploys pending Prisma migrations (`prisma migrate deploy`) and starts the API server |
| `npm run build:client` | Builds `@socket-talk/shared` and creates the production Vite bundle in `client/dist` |

---

## API Overview

| Domain | Endpoints |
| --- | --- |
| **Auth** | `POST /auth/signup`, `POST /auth/login`, `POST /auth/guest`, `POST /auth/logout`, `GET /auth/me`, `GET /auth/github`, `GET /auth/github/callback`, `GET /auth/github/pending-signup`, `POST /auth/github/pending-signup` |
| **Conversations** | `GET /conversations`, `GET /conversations/:conversationId/messages` (`?before=`, `?after=`, `?around=`), `POST /conversations/:conversationId/messages`, `POST /conversations/:conversationId/read` |
| **Direct Messages** | `GET /directs/:userId`, `POST /directs/:userId/messages` |
| **Groups** | `GET /groups` (`?q=`), `POST /groups`, `GET /groups/:conversationId`, `GET /groups/:conversationId/members`, `POST /groups/:conversationId/members`, `DELETE /groups/:conversationId/members`, `PATCH /groups/:conversationId/group-image` |
| **Users** | `GET /users` (`?q=`), `GET /users/:userId`, `PATCH /users/me/avatar` |
| **WebSocket** | `WS /ws` (server pushes `new_message`, `message_read`, `new_dm`) |
