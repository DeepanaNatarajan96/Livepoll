# LivePoll

LivePoll is a real-time polling app for creating a poll, sharing it with an audience, and watching results update without refreshing the page.

**Live demo:** https://livepoll-1-faf5.onrender.com

## Features

- Sign up and log in to create and manage polls.
- Share a public voting link; audience members can vote without an account.
- Stream live vote totals and viewer counts to poll pages.
- Close or reopen polls, reset votes, and control the presentation display.
- Use a projector-friendly display screen, share QR codes, and export results as CSV.
- Protect poll operations with ownership checks, server-side validation, and rate limits.

## Technology

| Layer | Technologies | Responsibilities |
|---|---|---|
| Frontend | React, Vite | Poll creation, voting, dashboard, live results, and display screens |
| Backend | Go, Gin | REST API, authentication, validation, and Server-Sent Events (SSE) |
| Database | MongoDB | Durable storage for users, polls, and votes |
| Realtime | Redis | Vote counters, Pub/Sub updates, viewer counts, and rate limiting |

### Live results flow

1. The API validates a vote and saves it to MongoDB. A unique index on `(pollId, voterId)` prevents duplicate votes.
2. Redis updates the poll's fast vote counter and publishes the new totals.
3. The backend forwards those updates to connected browsers over SSE.
4. If a Redis counter is missing, the backend rebuilds it from MongoDB.

MongoDB is the durable source of truth; Redis supports fast updates and realtime delivery.

## Project structure

```text
backend/       Go API, configuration, models, handlers, middleware, and storage
frontend/      React application and Vite configuration
Dockerfile     Builds the frontend and backend into one deployable image
docker-compose.yml  Local MongoDB and Redis services
.env.example   Example environment variable names and local defaults
```

## Run locally (Windows PowerShell)

Prerequisites: Go 1.26+, Node.js 20+, npm, and Docker Desktop.

1. Start the local database services from the project root:

   ```powershell
   docker compose up -d
   ```

2. In a PowerShell terminal, configure and run the backend:

   ```powershell
   $env:PORT = "8080"
   $env:MONGO_URI = "mongodb://localhost:27017"
   $env:MONGO_DB = "livepoll"
   $env:REDIS_URL = "redis://localhost:6379"
   $env:JWT_SECRET = "replace-this-with-a-random-secret-of-at-least-16-characters"
   Set-Location .\backend
   go run .
   ```

3. In a second terminal, start the frontend:

   ```powershell
   Set-Location .\frontend
   npm ci
   npm run dev
   ```

   Open the Vite URL shown in the terminal (normally `http://localhost:5173`). The dev server proxies `/api` requests to the backend on port 8080.

The Go service reads configuration from environment variables; it does not automatically load `.env` files. `.env.example` documents the variables and safe local defaults. Do not commit real credentials.

## Configuration

| Variable | Required | Default | Description |
|---|---:|---|---|
| `PORT` | No | `8080` | HTTP server port |
| `MONGO_URI` | No | `mongodb://localhost:27017` | MongoDB connection URI |
| `MONGO_DB` | No | `livepoll` | MongoDB database name |
| `REDIS_URL` | No | `redis://localhost:6379` | Redis connection URL |
| `JWT_SECRET` | Yes | None | Signing secret, at least 16 characters |
| `STATIC_DIR` | No | `./static` | Built frontend directory served by the Go app |

## Build and test

```powershell
Set-Location .\backend
go test ./...

Set-Location ..\frontend
npm ci
npm run build
```

## Deployment

The root `Dockerfile` builds the React frontend and Go API into one image. Deploy it as a Docker web service (for example, on Render), and configure `MONGO_URI`, `MONGO_DB`, `REDIS_URL`, and a strong `JWT_SECRET` in the hosting provider's environment settings. Use managed MongoDB and Redis services and follow their network-access guidance; do not commit production connection strings or secrets.

## API overview

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/api/healthz` | Health check |
| `POST` | `/api/auth/signup`, `/api/auth/login` | Register and log in |
| `GET` | `/api/auth/me` | Current authenticated user |
| `POST` | `/api/polls` | Create a poll |
| `GET` | `/api/my/polls` | List the signed-in user's polls |
| `GET` | `/api/polls/:id` | Get a poll and its results |
| `POST` | `/api/polls/:id/vote` | Submit a vote |
| `GET` | `/api/polls/:id/stream` | Receive live updates over SSE |
| `PATCH` | `/api/polls/:id/close` | Close or reopen a poll |
| `POST` | `/api/polls/:id/reset` | Reset poll votes |
| `PATCH` | `/api/polls/:id/display` | Set the display state |
| `DELETE` | `/api/polls/:id` | Delete a poll |

## Attribution

This project is associated with the source repository [racher100/livepollnew](https://github.com/racher100/livepollnew). The included presentation script credits Racher G.
