# Blockchain Task Monitoring System

This project is now a full-stack monitoring app for blockchain-linked tasks such as:

- smart contract execution deadlines
- task completion events emitted on-chain
- stale jobs that have not advanced after a block threshold
- off-chain operational tasks that depend on blockchain state

## What It Includes

- React dashboard for operators
- Express API for task management
- polling-based monitoring service
- SQLite-backed task persistence
- `ethers`-powered RPC integration with mock fallback
- admin login for protected writes
- dashboard metrics for healthy, warning, and critical tasks
- production static hosting for the built frontend

## Project Structure

- `src/server.ts`: application entrypoint
- `src/app.ts`: Express app wiring
- `src/services/monitorService.ts`: monitoring loop
- `src/services/blockchainClient.ts`: blockchain adapter
- `src/services/authService.ts`: admin authentication
- `src/db/database.ts`: SQLite initialization and access
- `src/repositories/taskRepository.ts`: SQLite-backed repository
- `src/routes/taskRoutes.ts`: API routes
- `src/routes/authRoutes.ts`: login and session routes
- `client/App.tsx`: dashboard screen
- `client/api.ts`: frontend API client
- `client/styles.css`: dashboard design
- `vite.config.ts`: frontend bundler configuration

## Backend API

- `GET /api/health`
- `POST /api/auth/login`
- `GET /api/auth/session`
- `GET /api/overview`
- `GET /api/tasks`
- `GET /api/tasks/:id`
- `POST /api/tasks` (admin only)

## Task Model

Each monitored task tracks:

- `name`
- `chainId`
- `contractAddress`
- `expectedEvent`
- `eventSignature`
- `checkWindowBlocks`
- `status`
- `health`
- `lastCheckedBlock`
- `lastEventBlock`

## Full-Stack Quick Start

1. Install dependencies:

```bash
npm install
```

2. Copy the example environment file:

```bash
copy .env.example .env
```

3. Update `.env` with a secure admin password and, optionally, an RPC URL for live blockchain reads.

4. Start backend and frontend together:

```bash
npm.cmd run dev
```

5. Open the dashboard:

- [http://localhost:5173](http://localhost:5173)

The API runs on:

- [http://localhost:4000/api/health](http://localhost:4000/api/health)

## Production Build

```bash
npm.cmd run build
npm.cmd start
```

The backend serves the built frontend from `client-dist/`.

## Windows Notes

If PowerShell blocks the `npm` shim, use `npm.cmd` instead of `npm`.

For a backend-only start on Windows:

```bash
npm.cmd run dev:backend
```

## Authentication

Use the admin login form in the dashboard. The password is validated against `ADMIN_PASSWORD`, and successful login returns a signed bearer token used for protected writes.

## Example Task Payload

```json
{
  "name": "Escrow Release Watcher",
  "chainId": 11155111,
  "contractAddress": "0x1234567890abcdef1234567890abcdef12345678",
  "expectedEvent": "FundsReleased",
  "eventSignature": "FundsReleased(address,uint256)",
  "checkWindowBlocks": 120
}
```

## Next Steps

- persist tasks in PostgreSQL or MongoDB for team environments
- add wallet-aware views and richer role-based authentication
- add websocket updates for near real-time monitoring
- connect alerts through email, Slack, or Telegram
