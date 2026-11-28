# ArenaX — Live Multiplayer Quiz Arena

![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=nextdotjs)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-Java%2021-brightgreen?logo=springboot)
![WebSockets](https://img.shields.io/badge/WebSockets-STOMP-blue)
![Redis](https://img.shields.io/badge/Redis-session%20state-red?logo=redis)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-durable%20data-blue?logo=postgresql)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)
![License](https://img.shields.io/badge/license-MIT-green)

> A server-authoritative live quiz platform where phones become controllers and a shared screen keeps the whole room in sync.

---

## ✨ Features

- **Private rooms** — host creates a room, shares a high-entropy code or invite link
- **Four match modes** — Classic, Meme Rush, Quant Sprint, Logic Lab
- **Server-owned clock** — the backend ends each question; client timestamps are ignored
- **First-answer-wins** — atomic `putIfAbsent` with a 250 ms grace window for network jitter
- **Per-player option shuffle** — each player sees shuffled options; the server maps back to canonical IDs
- **Reconnect snapshots** — players re-join mid-match and resume from the current state
- **Projector view** — `/projector/<code>` for auditorium display with live leaderboard
- **Question library** — create, edit, reorder, duplicate, archive, and restore question sets
- **League standings** — weekly, monthly, and all-time college leaderboards
- **Match analytics** — per-question answer distribution, CSV export
- **50-player load simulation** — `simulation/` script exercises a live match at scale

---

## 🏗️ Architecture

```
ArenaX
├── frontend/        Next.js 15 (App Router) + Tailwind + STOMP client
├── backend/         Java 21 + Spring Boot — game engine, REST API, WebSocket broker
│   └── STOMP over WebSocket, RabbitMQ relay, Redis room state
├── deploy/          HAProxy config for multi-replica routing
├── simulation/      50-player WebSocket load test script
└── docker-compose.yml
```

**Why server-authoritative?**
The server owns the round clock and scoring. Only the first valid answer per player per question is accepted. Public STOMP messages never contain the correct answer.

**State layers:**
- **PostgreSQL** — question sets, colleges, match history, college points (durable)
- **Redis** — 24-hour room/player/admin session snapshots, distributed room locks, phase reconciliation across replicas

---

## 🚀 Quick Start (Docker)

```bash
git clone https://github.com/DwizSharma/arena-x-multiplayer.git
cd arena-x-multiplayer
cp .env.example .env        # set DB_PASSWORD, ARENA_ADMIN_USERNAME, ARENA_ADMIN_PASSWORD
docker compose up --build
```

Open **http://localhost:3000**, sign in as Faculty Host, create a room, and share the code. Students join with just a name and college — no account needed.

Open `/projector/<ROOM_CODE>` for the big-screen view.

> Never use the sample `.env.example` values for a public deployment.

---

## 🛠 Local Dev (without Docker)

Requires: Java 21, Maven, PostgreSQL, Redis, Node 20+

```bash
# Start backing services
docker compose up -d postgres redis

# Backend — terminal 1
set -a; source .env; set +a
cd backend && mvn spring-boot:run

# Frontend — terminal 2
export NEXT_PUBLIC_API_URL=http://localhost:8080
export NEXT_PUBLIC_WS_URL=ws://localhost:8080/ws-arena
cd frontend && npm install && npm run dev
```

---

## ⚙️ Environment Variables

| Variable | Description |
|---|---|
| `DB_PASSWORD` | PostgreSQL password |
| `ARENA_ADMIN_USERNAME` | Host/faculty login username |
| `ARENA_ADMIN_PASSWORD` | Host/faculty login password |
| `NEXT_PUBLIC_API_URL` | Backend REST base URL (frontend) |
| `NEXT_PUBLIC_WS_URL` | Backend WebSocket URL (frontend) |

---

## 🗺️ Room Flow

```
LOBBY → QUESTION_INTRO (3s) → QUESTION_ACTIVE (20–45s) → QUESTION_REVEAL (5s) → ROUND_LEADERBOARD (5s) → … → PODIUM
```

The question ends early if every player has answered.

---

## 🔫 Load Simulation

```bash
# Backend must be running and a room must exist (not yet started)
cd simulation
node simulate.js --room <CODE> --players 50
```

---

## 📄 License

MIT © [DwizSharma](https://github.com/DwizSharma)
