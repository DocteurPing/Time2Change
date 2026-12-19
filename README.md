# Time2Change

> **Should you exchange your money right now?** Time2Change answers that question by analysing historical exchange-rate data and telling you whether the current rate is near the top, bottom, or middle of its recent range.

---

## What it does

You pick a currency pair (e.g. EUR/USD) and a lookback window (up to 365 days). The app:

1. Loads the stored historical rates for that pair.
2. Finds where today's rate sits inside the observed min–max range.
3. Returns a plain-English recommendation — **Change Now**, **Wait**, or **Neutral** — along with a confidence score.

---

## Architecture

The project is a Rust workspace split into focused crates, following a clean/hexagonal layering:

| Crate | Role |
|---|---|
| `domain` | Pure business logic — currency types, time series, rate quality scoring, math indicators |
| `application` | Use cases (`AnalyzePair`, `IngestRates`, `SyncCurrencies`) and port traits |
| `infrastructure` | PostgreSQL repositories and DB migrations |
| `api` | Axum HTTP server — exposes the REST endpoints |
| `ingestion` | Background service — backfills history, then polls for new rates |
| `frontend` | Leptos/WebAssembly UI — the browser dashboard |
| `shared` | Cross-cutting utilities (tracing setup, etc.) |

---

## Tech stack

- **Rust** — entire stack, end to end
- **Tokio** — async runtime
- **Axum** — REST API
- **Leptos** — reactive WebAssembly frontend
- **SQLx + PostgreSQL** — persistence
- **Trunk** — frontend build tool

---

## API endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/currencies` | Returns the list of available currency codes |
| `GET` | `/analyze?base=EUR&quote=USD&days=30` | Analyses the pair over the last N days (max 365) |

---

## Running with Docker

This is the recommended way to run the full stack. Everything — Postgres, the API, the ingestion worker, and the frontend — starts with a single command.

```sh
cp .env.example .env
# Edit .env and set POSTGRES_PASSWORD (required)
docker compose up --build
```

Open `http://localhost` in your browser.

### How it's wired

| Service | Image | Exposed |
|---|---|---|
| `postgres` | `postgres:16-alpine` | Internal only |
| `api` | Built from `Dockerfile` (target `api`) | Internal only |
| `ingestion` | Built from `Dockerfile` (target `ingestion`) | Internal only |
| `frontend` | Built from `Dockerfile.frontend` | `PORT` (default `80`) |
| `postgres-test` | `postgres:16-alpine` | `127.0.0.1:5432` — tests only, not started by default |

nginx is the only public entry point. It serves the WASM frontend and reverse-proxies `/currencies` and `/analyze` to the API container on the internal Docker network — the backend port is never exposed to the host.

### Build args

`API_BASE_URL` is baked into the WASM binary at **compile time**. The default (`http://localhost`) works out of the box with the nginx proxy setup. For a production deployment update it in `.env` before building:

```sh
API_BASE_URL=https://time2change.example.com docker compose build
```

### Dockerfile layout

- **`Dockerfile`** — multi-stage backend build using `cargo-chef`. The `planner` and `builder` stages are shared between `api` and `ingestion`, so dependencies are only compiled once.
- **`Dockerfile.frontend`** — Trunk/WASM build with BuildKit cache mounts for the Cargo registry, served by `nginx:1.27-alpine`.

---

## Getting started (without Docker)

### Prerequisites

- Rust (stable, edition 2024)
- PostgreSQL
- [`Trunk`](https://trunkrs.dev/) for the frontend (`cargo install trunk`)
- `wasm32-unknown-unknown` target (`rustup target add wasm32-unknown-unknown`)

### Environment variables

| Variable | Service | Required | Default | Description |
|---|---|---|---|---|
| `DATABASE_URL` | api, ingestion | ✅ | — | Postgres connection string |
| `BIND_ADDR` | api | ❌ | `0.0.0.0:8080` | Address the API server listens on |
| `CURRENCIES` | ingestion | ❌ | _(empty)_ | Comma-separated currency codes to ingest |
| `START_DATE` | ingestion | ❌ | `2026-01-01T00:00:00Z` | Earliest date to fetch rates from |
| `BACKFILL_INTERVAL_SECS` | ingestion | ❌ | `1` | Delay between two historical months while backfilling |
| `POLL_INTERVAL_SECS` | ingestion | ❌ | `21600` (6 h) | Delay between two steady-state polls |
| `API_BASE_URL` | frontend | ❌ | `http://127.0.0.1:3000` | API base URL baked into WASM at build time |

Copy `.env.example` to `.env` and fill in the values (or export them directly).

### Start the ingestion service

```sh
cargo run -p ingestion
```

The service runs in two phases:

1. **Backfill** — walks complete calendar months from `START_DATE` up to the
   current month, pausing `BACKFILL_INTERVAL_SECS` between them. Months already
   present in the database are skipped, so restarting does not re-download
   history that is already stored.
2. **Steady state** — once caught up, it re-fetches a trailing 35-day window
   every `POLL_INTERVAL_SECS` to pick up newly published rates and late upstream
   corrections. This phase runs until the process is asked to shut down.

### Start the API server

```sh
cargo run -p api
```

### Start the frontend (dev)

```sh
cd crates/frontend
trunk serve
```

---

## Project conventions

- `unsafe` code is **forbidden** across the entire workspace.
- Clippy `pedantic` + `nursery` lints are enabled — the codebase is held to a high standard.
- `unwrap` / `expect` / `panic` / `todo!` are all treated as warnings, not escape hatches.
- All public items must be documented (`missing_docs = "warn"`).

---

## Running the tests

The `infrastructure` tests run against a real PostgreSQL database. Start the one defined in `docker-compose.yml`:

```sh
docker compose up -d --wait postgres-test
```

Point `DATABASE_URL` at it, either in `.env` or in your shell:

```sh
DATABASE_URL=postgres://time2change:time2change@localhost:5432/time2change_test
```

Then run the tests:

```sh
cargo test --workspace
```

If they fail with `PoolTimedOut`, the test database isn't running. Its data is kept in memory and is separate from the app's `postgres` service. To remove it:

```sh
docker compose rm -sf postgres-test
```
