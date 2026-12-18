# proj-synth

proj-synth is a full-stack music streaming and playlist management application built with React, Express, Prisma, and YouTube audio streaming.

It provides real-time playback, queue and repeat controls, JWT authentication, user-owned playlists, and LRC-synchronized lyrics.

## Key Features

- **YouTube audio streaming:** Audio extraction with `yt-dlp` and `ffmpeg`, streamed through the Express API.
- **Track discovery:** Debounced search for tracks and automatic related-track recommendations.
- **User authentication:** JWT login and registration with `bcryptjs` password hashing.
- **Playlist management:** Create playlists and add or remove tracks from a user-owned library.
- **Dynamic queue:** Reordering, shuffle, repeat modes, continuous playback recommendations, and persistent volume.
- **Synced lyrics:** LRC parsing with active-line highlighting and track seeking.
- **Modern dark UI:** Tailwind CSS, Framer Motion, Lucide icons, equalizer animations, and dynamic artwork backgrounds.

## Tech Stack

### Frontend

- **Framework:** React 18 (Vite)
- **Styling:** Tailwind CSS, Framer Motion
- **State management:** React Context API
- **Icons:** Lucide React
- **Routing:** React Router

### Backend

- **Runtime:** Node.js (Express)
- **Database:** SQLite by default
- **ORM:** Prisma
- **Media Tools:** `yt-dlp`, `ffmpeg`
- **Authentication:** JWT and `bcryptjs`

### DevOps & Infrastructure

- **Containerization:** Docker & Docker Compose (Multi-stage builds)
- **Web server:** Nginx
- **CI/CD:** GitHub Actions and GitHub Container Registry

## Prerequisites

For local development:

- Node.js 20+
- npm
- `ffmpeg`
- `yt-dlp`

Docker Compose is also supported and includes the backend media dependencies in the container.

## Local Development

1. Install frontend dependencies:

   ```bash
   npm install
   ```

2. Install backend dependencies:

   ```bash
   cd server && npm install && cd ..
   ```

3. Create the environment file:

   ```bash
   cp .env.example .env
   cp .env.example server/.env
   ```

   Change `JWT_SECRET` from the example value before exposing the app outside a local development environment.

4. Apply the Prisma schema:

   ```bash
   cd server
   npx prisma generate
   npx prisma migrate deploy
   ```

5. Start the backend:

   ```bash
   npm start
   ```

6. In a second terminal, start the frontend:

   ```bash
   npm run dev
   ```

The frontend is available at `http://localhost:5173` and the API at `http://localhost:5000`.

## Docker

Build and start the complete stack:

```bash
docker compose up --build -d
```

Open `http://localhost`. The Nginx frontend proxies `/api` requests to the backend.

Stop the stack:

```bash
docker compose down
```

Add `-v` to `docker compose down` to remove the named volumes and reset persisted data.

> The Compose file includes a PostgreSQL 16 service, but the current Prisma schema uses SQLite. PostgreSQL support requires updating the schema provider and `DATABASE_URL`, and provisioning Prisma migrations for PostgreSQL.

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `PORT` | Backend server port | `5000` |
| `FRONTEND_PORT` | Docker frontend/Nginx port | `80` |
| `JWT_SECRET` | Secret used to sign authentication tokens | Example fallback in server code |
| `CLIENT_URL` | Comma-separated allowed CORS origins | `http://localhost:5173` |
| `VITE_API_BASE_URL` | Frontend API base URL | `/api` in production |
| `DATABASE_URL` | Prisma SQLite database URL | `file:./dev.db` |

## Available Scripts

### Frontend

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the frontend for production |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run JavaScript type checking |
| `npm run preview` | Preview the production build |

### Backend

Run these commands from `server/`:

| Command | Description |
| --- | --- |
| `npm start` | Start the Express server |
| `npm run build` | Check server JavaScript syntax |
| `npm run lint` | Check server JavaScript syntax |

## Project Structure

```text
.
├── src/                  # React application
├── server/               # Express API
│   └── prisma/           # Prisma schema and migrations
├── client/               # Frontend Dockerfile and Nginx config
├── docker-compose.yml    # Docker services
└── .github/workflows/    # Docker build and GHCR workflow
```

## API Health

Check whether the backend is running:

```bash
curl http://localhost:5000/health
```

## License

Distributed under the MIT License. See [LICENSE](LICENSE).

---
