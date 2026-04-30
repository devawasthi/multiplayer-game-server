# Multiplayer Game Server

A real-time multiplayer gaming platform where players can sign in with Google or continue as guests, create rooms, join rooms by ID, chat, and play turn-based games together. The first game is Pig, and the backend is structured so more games can be added through a handler registry.

## GitHub Repository

This is a monorepo managed with npm workspaces. The project contains:
- `multiplayer-backend/` - Backend server
- `multiplayer-frontend/` - Frontend application

### Quick Start for Contributors

1. Clone the repo: `git clone <your-repo-url>`
2. Install all dependencies: `npm install` (runs for both frontend and backend)
3. Follow the [Quick Local Start](#quick-local-start) instructions below

## What This Project Includes

- React + Vite frontend
- Express + Socket.IO backend
- Redis-backed room, chat, player, and game state
- Firebase Authentication for Google sign-in
- Guest mode using localStorage-backed player IDs
- Socket.IO reconnects with exponential backoff
- 5-minute disconnect grace window before room cleanup
- Shared socket constants and game IDs across frontend/backend

## Prerequisites

- Node.js 18+
- npm
- Docker Desktop, recommended for Redis
- A Firebase project if you want Google login locally or in production

Guest mode can be used without a real Firebase user, but the frontend still initializes Firebase from environment variables.

## Quick Local Start

Open three terminal tabs from the project root.

### 1. Start Redis

```bash
docker compose up redis -d
```

If you do not use Docker, install Redis locally and run:

```bash
redis-server
```

### 2. Start the Backend

```bash
cd multiplayer-backend
npm install
npm run dev
```

The backend runs on:

```text
http://localhost:4000
```

### 3. Start the Frontend

```bash
cd multiplayer-frontend
npm install
npm run dev
```

The frontend runs on:

```text
http://localhost:5173
```

Open `http://localhost:5173`, enter as a guest or Google user, create a room, then open the room URL in another browser/incognito window to test multiplayer locally.

## Environment Setup

### Backend `.env`

Create or update `multiplayer-backend/.env`:

```env
PORT=4000
REDIS_URL=redis://localhost:6379
CORS_ORIGIN=http://localhost:5173
FIREBASE_PROJECT_ID=your-firebase-project-id
GOOGLE_APPLICATION_CREDENTIALS=./serviceAccountKey.json
```

For Google auth, download a Firebase Admin service account JSON file:

1. Open Firebase Console.
2. Go to Project settings > Service accounts.
3. Generate a new private key.
4. Save it as `multiplayer-backend/serviceAccountKey.json`.
5. Never commit this file.

### Frontend `.env`

Create or update `multiplayer-frontend/.env`:

```env
VITE_BACKEND_URL=http://localhost:4000
VITE_FIREBASE_API_KEY=your-web-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-firebase-project-id
```

Find these values in Firebase Console > Project settings > General > Your apps > Web app.

## Useful Commands

Backend:

```bash
cd multiplayer-backend
npm run dev      # local development
npm run build    # compile TypeScript
npm start        # build and run dist/index.js
```

Frontend:

```bash
cd multiplayer-frontend
npm run dev        # local development
npm run build      # lint, type-check, and build
npm run preview    # preview production build locally
npm run lint
npm run type-check
```

Full stack with Docker:

```bash
docker compose up
```

The current compose file starts Redis and the backend. Run the frontend separately with `npm run dev`.

## Public Hosting Guide

For a public launch, host these pieces separately:

- Frontend: Vercel, Netlify, Cloudflare Pages, or Firebase Hosting
- Backend: Render, Railway, Fly.io, Google Cloud Run, AWS ECS, or another Node/WebSocket-capable host
- Redis: Upstash, Redis Cloud, Railway Redis, Render Redis, or a managed Redis service
- Firebase: Google sign-in and token verification

### Recommended First Deployment

For the simplest first public version:

1. Deploy Redis to Upstash or Redis Cloud.
2. Deploy the backend to Render/Railway/Fly.io with WebSocket support.
3. Deploy the frontend to Vercel/Netlify.
4. Set frontend `VITE_BACKEND_URL` to the public backend URL.
5. Set backend `CORS_ORIGIN` to the public frontend URL.
6. Add the public frontend domain to Firebase Authorized domains.
7. Use environment variables or secret files for Firebase Admin credentials.

### Backend Production Variables

```env
PORT=4000
REDIS_URL=rediss://your-managed-redis-url
CORS_ORIGIN=https://your-frontend-domain.com
FIREBASE_PROJECT_ID=your-firebase-project-id
GOOGLE_APPLICATION_CREDENTIALS=/path/to/serviceAccountKey.json
```

Some hosts make file-based secrets awkward. If that happens, update `src/config/firebase.ts` later to read service account JSON from a single environment variable such as `FIREBASE_SERVICE_ACCOUNT_JSON`.

### Frontend Production Variables

```env
VITE_BACKEND_URL=https://your-backend-domain.com
VITE_FIREBASE_API_KEY=your-web-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-firebase-project-id
```

### Production Checks

- Backend root URL returns `Hello from Multiplayer Game Backend!`
- Frontend can connect to Socket.IO without CORS errors
- Guest room creation works
- Google sign-in works from the deployed domain
- Two browser sessions can join the same room
- Refreshing or briefly disconnecting rejoins within the 5-minute grace window

## Automated Deployment

This project uses GitHub Actions for CI/CD:

- **CI Workflow**: Runs on all PRs and pushes to main/develop
  - Lints frontend code
  - Type-checks TypeScript
  - Builds both backend and frontend

- **Deploy Workflow**: Runs on pushes to main
  - Deploys frontend to Vercel
  - Deploys backend to Render
  - Runs health checks

### Required GitHub Secrets

Add these in GitHub repo Settings > Secrets and variables > Actions:

- `VERCEL_TOKEN` - Vercel authentication token
- `RENDER_DEPLOY_HOOK_URL` - Render deploy hook URL
- `BACKEND_URL` - Production backend URL for health checks

## Adding New Games

1. Create a backend handler in `multiplayer-backend/src/socketHandlers/` using `pigGameHandler.ts` as the pattern.
2. Register it in `multiplayer-backend/src/socketHandlers/index.ts`.
3. Add the game ID to `GameId` in both backend and frontend `src/constants/index.ts`.
4. Add all new socket event names to `SOCKET_EVENTS` in both constants files.
5. Persist game state with helpers in `multiplayer-backend/src/rooms/redisRoomState.ts`.
6. Add a frontend hook in `multiplayer-frontend/src/hooks/`.
7. Add a game component under `multiplayer-frontend/src/components/games/`.
8. Wire the component into `multiplayer-frontend/src/pages/Room.tsx`.

## Project Structure

```text
multiplayer-game-server/
  multiplayer-backend/
    src/
      config/             # Redis and Firebase Admin
      constants/          # Backend GameId and SOCKET_EVENTS
      core/               # Socket.IO server setup
      rooms/              # Redis game state helpers
      socketHandlers/     # Room handlers and game handlers
      types/              # Backend socket types
  multiplayer-frontend/
    src/
      components/         # UI and game components
      config/             # Firebase client setup
      constants/          # Frontend GameId and SOCKET_EVENTS
      context/            # Socket provider and auth handshake
      hooks/              # Room, chat, and game socket hooks
      pages/              # Lobby and room pages
  docker-compose.yml
```

## Current Game

- Pig Game: players roll dice, bank points, and race to the winning score.
