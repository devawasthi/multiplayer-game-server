# Contributing to Multiplayer Game Server

Thank you for your interest in contributing!

## Development Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/multiplayer-game-server.git
   cd multiplayer-game-server
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   - Copy `multiplayer-backend/.env.example` to `multiplayer-backend/.env`
   - Copy `multiplayer-frontend/.env.example` to `multiplayer-frontend/.env`
   - Fill in your Firebase credentials

4. **Start Redis**
   ```bash
   docker compose up redis -d
   ```

5. **Start the backend** (in a new terminal)
   ```bash
   npm run dev:backend
   ```

6. **Start the frontend** (in a new terminal)
   ```bash
   npm run dev:frontend
   ```

## Project Structure

- `multiplayer-backend/` - Express + Socket.IO + Redis backend
- `multiplayer-frontend/` - React + Vite frontend
- Root package.json uses npm workspaces

## Adding New Games

See the main [README.md](README.md#adding-new-games) for the complete guide.

## Code Style

- Frontend uses ESLint + Prettier (configured in `.eslintrc.cjs`)
- Run `npm run lint:frontend` before committing
- TypeScript is used throughout the project

## Pull Request Process

1. Create a feature branch from `main`
2. Make your changes
3. Run linting and type-checking locally
4. Push your branch and open a PR
5. CI will run automatically to validate your changes

## Questions?

Open an issue or reach out to the maintainers.
