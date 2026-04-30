# Multiplayer Game Server

## Overview
A multiplayer, multi-game platform built with Socket.IO, Redis, React, and Express. Players can join game rooms, play turn-based games, and chat in real time. The architecture supports adding new games via a handler registry pattern.

## Project Structure
```
multiplayer-game-server/
  multiplayer-backend/    # Express + Socket.IO + Redis backend
  multiplayer-frontend/   # React + Vite frontend
  docker-compose.yml      # Redis + backend orchestration
```

## Authentication
- **Google sign-in**: Firebase Auth on frontend, Firebase Admin SDK token verification on backend
- **Guest mode**: Player name + auto-generated UUID stored in localStorage only (no server-side account)
- Auth credentials are passed via `socket.handshake.auth` during connection

## Socket Architecture
- Socket.IO with Redis adapter for multi-instance support
- **Retry/Reconnect**: Client configured with exponential backoff (1s-5s, 10 attempts max)
- **5-minute grace window**: Disconnected players retain room membership and game scores for 5 minutes
- On reconnect, client re-emits `JOIN_ROOM` + `REGISTER_GAME_HANDLER` to restore session

## Adding New Games
1. Create a handler in `multiplayer-backend/src/socketHandlers/` following `pigGameHandler.ts` pattern
2. Register it in `multiplayer-backend/src/socketHandlers/index.ts` gameHandlers map
3. Add game ID to `GameId` enum in both backend and frontend `constants/index.ts`
4. Add socket events to `SOCKET_EVENTS` constant
5. Create frontend hook + component under `multiplayer-frontend/src/hooks/` and `components/games/`

## Conventions
- TypeScript throughout (strict mode)
- All socket event names defined in `constants/index.ts` (mirrored in frontend/backend)
- Game state persisted in Redis via `rooms/redisRoomState.ts` helpers
- Player identity: `playerId` (persistent UUID) distinct from `socket.id` (transient)
