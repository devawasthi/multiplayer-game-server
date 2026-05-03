# Multiplayer Game Server

## Overview

This is a multiplayer, multi-game platform built with Socket.IO, Redis, React, Vite, Express, and Firebase. Players can sign in with Google or continue as guests, create rooms, join a room by ID/link, chat, and play turn-based games in real time.

The project is intentionally structured so new games can be added later through a handler registry instead of rewriting the socket server.

## Local Development Runbook

From the project root, use three terminals.

### 1. Redis

```bash
docker compose up redis -d
```

Alternative:

```bash
redis-server
```

### 2. Backend

```bash
cd multiplayer-backend
npm install
npm run dev
```

Backend URL:

```text
http://localhost:4000
```

Required backend env:

```env
PORT=4000
REDIS_URL=redis://localhost:6379
CORS_ORIGIN=http://localhost:5173
FIREBASE_PROJECT_ID=your-firebase-project-id
GOOGLE_APPLICATION_CREDENTIALS=./serviceAccountKey.json
```

### 3. Frontend

```bash
cd multiplayer-frontend
npm install
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

Required frontend env:

```env
VITE_BACKEND_URL=http://localhost:4000
VITE_FIREBASE_API_KEY=your-web-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-firebase-project-id
```

## Public Hosting Notes

For detailed deployment instructions, see:
- **Render deployment (recommended)**: [BACKEND_RENDER_GUIDE.md](./BACKEND_RENDER_GUIDE.md) - Step-by-step guide for deploying both frontend and backend on Render
- **General deployment options**: [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) - Covers Vercel, Render, and other platforms

Deploy the app as three services:

- Frontend static app: Render, Vercel, Netlify, Cloudflare Pages, or Firebase Hosting
- Backend Node/WebSocket service: Render, Railway, Fly.io, Google Cloud Run, AWS ECS, or similar
- Redis: Upstash, Redis Cloud, Railway Redis, Render Redis, or another managed Redis provider

Production backend env should use the managed Redis URL and the deployed frontend origin:

```env
NODE_ENV=production
REDIS_URL=rediss://your-managed-redis-url
UPSTASH_REDIS_REST_URL=https://your-upstash-url.upstash.io
UPSTASH_REDIS_REST_TOKEN=your-upstash-token
CORS_ORIGIN=https://your-frontend-domain.com
FIREBASE_PROJECT_ID=your-firebase-project-id
FIREBASE_SERVICE_ACCOUNT_JSON={"type":"service_account"...}
```

Production frontend env should point at the deployed backend:

```env
VITE_BACKEND_URL=https://your-backend-domain.com
VITE_FIREBASE_API_KEY=your-web-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-firebase-project-id
```

Remember to add the deployed frontend domain in Firebase Authentication > Settings > Authorized domains.

## Project Structure

```text
multiplayer-game-server/
  multiplayer-backend/    # Express + Socket.IO + Redis backend
  multiplayer-frontend/   # React + Vite frontend
  docker-compose.yml      # Redis + backend orchestration
```

## Authentication

- Google sign-in: Firebase Auth on frontend, Firebase Admin SDK token verification on backend
- Guest mode: player name + generated UUID stored in localStorage only
- Auth credentials are passed through `socket.handshake.auth`
- `playerId` is persistent identity; `socket.id` is transient connection identity

## Socket Architecture

- Socket.IO server uses the Redis adapter for multi-instance support
- Client reconnects with exponential backoff: 1s to 5s, 10 attempts max
- Disconnected players keep room membership and game scores for 5 minutes
- On reconnect, the client re-emits `JOIN_ROOM` and `REGISTER_GAME_HANDLER`

## Adding New Games

1. Create a handler in `multiplayer-backend/src/socketHandlers/` following `pigGameHandler.ts`.
2. Register it in `multiplayer-backend/src/socketHandlers/index.ts`.
3. Add the game ID to `GameId` in both backend and frontend `constants/index.ts`.
4. Add all socket events to `SOCKET_EVENTS` in both constants files.
5. Store game state through `multiplayer-backend/src/rooms/redisRoomState.ts`.
6. Create a frontend hook under `multiplayer-frontend/src/hooks/`.
7. Create a frontend component under `multiplayer-frontend/src/components/games/`.
8. Render the new game from `multiplayer-frontend/src/pages/Room.tsx`.

## Conventions

- TypeScript throughout
- Keep socket event names mirrored in backend/frontend constants
- Keep game state in Redis so reconnects and multi-instance deployments work
- Do not commit `.env` files or Firebase service account JSON files
