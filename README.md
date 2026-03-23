# 🔭 soroban-event-indexer

> A plug-and-play event indexer for Soroban smart contracts — index, store, and query on-chain events via a clean REST API.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Node.js](https://img.shields.io/badge/Node.js-20%2B-green)
![Drips Wave Program](https://img.shields.io/badge/Drips-Wave%20Program-8B5CF6)

---

## 🧩 What Is This?

Soroban's RPC exposes contract events, but querying them efficiently at scale — filtering by topic, paginating by ledger, or subscribing in real time — requires purpose-built infrastructure. `soroban-event-indexer` is that infrastructure.

It continuously polls the Soroban RPC for contract events, decodes XDR payloads, persists them to PostgreSQL, and serves them through a typed REST API. Drop it next to any Soroban dApp as a backend service.

---

## 🏗️ Technical Architecture

### Indexer Core
- **Node.js 20 + TypeScript** — strongly typed polling daemon with graceful shutdown
- **`@stellar/stellar-sdk`** — `SorobanRpc.Server.getEvents()` with cursor tracking for reliable, resumable indexing
- **Configurable filters** — index all contracts or scope to specific contract IDs and event topics
- **Retry logic** — exponential backoff on RPC failures, dead-letter logging for failed events

### Database Layer
- **PostgreSQL 15** — primary event store with JSONB columns for raw and decoded payloads
- **Prisma ORM** — type-safe database client with migration-based schema evolution
- **Indexed columns** — `contract_id`, `topic`, `ledger_sequence`, `created_at` for fast filtered queries

### API Layer
- **Express.js** — lightweight REST API server
- **REST endpoints** — `/events`, `/events/:contractId`, `/events/:contractId/:topic` with cursor-based pagination
- **WebSocket (optional)** — real-time event push via `ws` library
- **Docker Compose** — one-command local stack (Node + PostgreSQL + optional Redis for caching)

---

## 🌊 Drips Wave Program

This repository is an **active participant in the [Drips Wave Program](https://www.drips.network/)**.

### How to Contribute & Earn Rewards

**Step 1 — Register on Drips**
1. Visit [drips.network](https://www.drips.network/) and connect your wallet
2. Search for `stellarforge-labs/soroban-event-indexer` under **Projects**
3. Follow the project to receive notifications for funded issues

**Step 2 — Browse Funded Issues**

| Label | Complexity | Scope Examples |
|-------|-----------|----------------|
| `drips:trivial` | Small fixes | Improve error messages, add a missing index migration, fix env var docs |
| `drips:medium` | Feature work | Add GraphQL endpoint, add Redis caching layer, write integration tests |
| `drips:high` | Architecture | Implement WebSocket push, add multi-RPC failover, build event decoder plugin system |

**Step 3 — Claim an Issue**
1. Find a `drips:*` tagged issue on the [Issues page](../../issues)
2. Comment to claim — maintainers respond within 24–48 hours
3. Branch format: `feat/issue-{number}-description`

**Step 4 — Submit & Earn**
1. Open a PR referencing the issue number
2. Ensure `npm test` passes and Docker Compose starts cleanly
3. After your PR is merged, Drips streams the reward to your wallet 🎉

> 💡 New contributors: start with `drips:trivial` issues to get familiar with the codebase before moving to larger features.

---

## 📁 Project Structure
```
soroban-event-indexer/
├── src/
│   ├── indexer/              # Polling daemon, cursor manager, event decoder
│   ├── api/
│   │   ├── routes/           # /events, /events/:contractId, /events/:topic
│   │   └── middleware/       # Auth, rate limiting, error handling
│   ├── db/
│   │   ├── migrations/       # Prisma migration files
│   │   └── models/           # Prisma schema definitions
│   └── utils/                # XDR decoding helpers, logger, retry utilities
├── config/                   # Environment config loader, RPC endpoint presets
├── tests/
│   ├── unit/                 # Decoder, cursor, and util unit tests
│   └── integration/          # Full indexer + DB integration tests
├── docker/                   # Dockerfile for the Node.js service
├── docker-compose.yml        # Node + PostgreSQL stack
├── .env.example              # Required environment variables template
├── package.json
└── README.md
```

---

## 🚀 Quick Start
```bash
# 1. Copy environment config
cp .env.example .env
# Fill in: RPC_URL, CONTRACT_IDS, DATABASE_URL

# 2. Start the full stack
docker-compose up -d

# 3. Run migrations
npx prisma migrate deploy

# 4. Start the indexer
npm run indexer

# 5. Query events
curl http://localhost:3000/events?contractId=C...&limit=20
```

---

## 📄 License

MIT © [StellarForge Labs](https://github.com/stellarforge-labs)
