# Inventory Manager

A role-based inventory and order management system built with FastAPI, PostgreSQL and Next.js. Admins maintain the catalogue and staff, warehouse staff record stock movements, sales staff manage customers and orders, and everyone works from one consistent, audited stock ledger.

![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.143-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)

## Highlights

- **Server-side sessions, not JWTs** — an opaque, hashed (SHA-256) session token in an `HttpOnly`, `SameSite=Lax` cookie, with a per-session CSRF token. Sessions can be revoked server-side.
- **Role enforcement on the server** — three roles (`admin`, `warehouse`, `sales`) enforced by FastAPI dependencies on every write route; the UI only hides what the API already refuses.
- **Race-safe stock and orders** — stock rows and orders are locked (`SELECT ... FOR UPDATE`) inside the transaction, so two simultaneous confirmations cannot oversell the same stock. Covered by dedicated concurrency tests.
- **Stock ledger** — every change is an immutable movement (`receipt`, `issue`, `adjustment`) with a `clock_timestamp()` timestamp; current stock levels are derived from, and always consistent with, the ledger.
- **Order lifecycle with database-level guarantees** — `draft → confirmed | cancelled`, with a `CHECK` constraint tying each status to its timestamps, so an invalid state cannot be stored even by buggy code.
- **Login hardening** — Argon2 password hashing with transparent rehash, constant-time behaviour for unknown users, and rate limiting per account and per IP.
- **Typed end to end** — the frontend consumes TypeScript types generated from the API's OpenAPI schema (`openapi-typescript` + `openapi-fetch`).
- **Safe-by-default tooling** — a test-database guard makes it impossible for the test suite to touch the development database.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [User Roles](#user-roles)
- [Order and Stock Flow](#order-and-stock-flow)
- [API Overview](#api-overview)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Testing](#testing)
- [Continuous Integration](#continuous-integration)
- [Production Notes](#production-notes)
- [How to Review](#how-to-review)
- [Author](#author)

## Features

**Catalogue**
- Products, categories and suppliers with search, filters and pagination
- Admin-only create and update; every authenticated user can read

**Inventory**
- Current stock level per product
- Movement history with receipts, issues and manual adjustments
- Warehouse staff and admins can record movements

**Customers and orders**
- Customer records managed by admin and sales
- Draft orders with editable line items, then confirm or cancel
- Confirming an order issues stock atomically; cancelling releases it

**Staff and access**
- Admins create and manage staff accounts and roles
- Login, logout and current-session endpoints, with rate limiting
- First admin created from the command line

**Frontend**
- Login screen, app shell, products and stock page, orders list, order form and order detail
- Data fetching and caching with TanStack Query, styling with Tailwind CSS 4

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | Python 3.14, FastAPI, Pydantic v2, Click (CLI) |
| Database | PostgreSQL 17 via psycopg 3, SQLAlchemy 2.1 ORM |
| Migrations | Alembic |
| Auth | Argon2 (`argon2-cffi`), server-side sessions, CSRF tokens |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Data layer | TanStack Query, `openapi-fetch`, `openapi-typescript` |
| Testing | pytest, httpx; Vitest, Testing Library, jsdom |
| Tooling | uv, ruff, ESLint, Docker Compose, GitHub Actions |

## Getting Started

### Prerequisites

- Docker with Docker Compose
- Node.js 24 (frontend runs natively, no Docker needed)
- Python 3.14 and [uv](https://docs.astral.sh/uv/) only if you want to run the backend outside Docker

### Run the API

From the repository root:

```bash
docker compose up -d api
```

This starts PostgreSQL, runs the Alembic migrations, then serves the API at http://localhost:8000 (interactive docs at `/docs`).

Create the first administrator:

```bash
docker compose exec api python -m app.cli create-admin --email you@example.com --full-name "Your Name"
```

Useful commands:

```bash
docker compose logs -f api
docker compose stop api
docker compose build api
```

Run `docker compose build api` after changing `pyproject.toml` or `uv.lock`.

### Run the frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:3000 and sign in with the admin you created.

### Run the backend without Docker

```bash
cd backend
python -m uv run python -m uvicorn app.main:app --reload
python -m uv run python -m app.cli db-check
```

## Configuration

Configuration is read from environment variables. Copy `backend/.env.example` and `frontend/.env.example` and adjust.

```env
APP_ENV=development
DATABASE_URL=postgresql+psycopg://inventory:inventory_local_dev@127.0.0.1:55432/inventory_dev
TEST_DATABASE_URL=postgresql+psycopg://inventory:inventory_local_test@127.0.0.1:55433/inventory_test
CORS_ORIGINS=http://localhost:3000
LOGIN_MAX_ATTEMPTS=5
LOGIN_WINDOW_MINUTES=15
LOGIN_MAX_ATTEMPTS_PER_IP=30
```

Frontend:

```env
API_ORIGIN=http://localhost:8000
```

The Compose credentials are throwaway local-development values. Never commit real secrets; `.env` files are git-ignored.

## User Roles

| Role | Can do |
| --- | --- |
| `admin` | Everything: staff management, products, categories, suppliers, customers, orders, stock movements |
| `warehouse` | Read everything; record stock movements |
| `sales` | Read everything; create and edit customers; create, edit, confirm and cancel orders |

Every authenticated user can read the catalogue, stock levels and orders. Writes are guarded server-side by `require_role(...)`.

## Order and Stock Flow

1. A sales user creates a **draft** order for a customer and sets its line items.
2. Drafts can be edited freely; nothing is reserved yet.
3. **Confirm** locks the order and the affected stock rows in one transaction, checks availability, issues the stock through the movement ledger and stamps `confirmed_at`.
4. **Cancel** stamps `cancelled_at` and releases any stock the order had issued.
5. A database `CHECK` constraint guarantees that status and timestamps always agree, and confirmed or cancelled orders cannot be edited.

Two users confirming competing orders for the last units of a product are serialised by the row locks: one succeeds, the other receives a clear error. See `test_order_concurrency.py` and `test_inventory_concurrency.py`.

## API Overview

All routes live under `/api/v1`. The full schema is at `/openapi.json`.

| Area | Routes | Write access |
| --- | --- | --- |
| Auth | `POST /auth/login`, `POST /auth/logout`, `GET /auth/me` | public login |
| Users | `GET/POST /users`, `GET/PATCH /users/{id}` | admin |
| Products | `GET/POST /products`, `GET/PATCH /products/{id}` | admin |
| Categories | `GET/POST /categories`, `GET/PATCH /categories/{id}` | admin |
| Suppliers | `GET/POST /suppliers`, `GET/PATCH /suppliers/{id}` | admin |
| Customers | `GET/POST /customers`, `GET/PATCH /customers/{id}` | admin, sales |
| Inventory | `GET /inventory/stock`, `GET/POST /inventory/movements` | admin, warehouse |
| Orders | `GET/POST /orders`, `GET/PATCH /orders/{id}`, `PUT /orders/{id}/items`, `POST /orders/{id}/confirm`, `POST /orders/{id}/cancel` | admin, sales |
| Health | `GET /health` | public |

Errors use a consistent JSON shape with a machine-readable `code`.

## Architecture

The backend is organised by domain, each package following the same layering so routes stay thin.

| Layer | Responsibility | Location |
| --- | --- | --- |
| Models | SQLAlchemy tables and constraints | `app/<domain>/models.py` |
| Schemas | Pydantic request and response contracts | `app/<domain>/schemas.py` |
| Services | Business rules, transactions, locking | `app/<domain>/service.py` |
| Routes | HTTP, auth dependencies, status codes | `app/<domain>/routes.py` |

- **Auth** — `current_session` resolves the cookie to a user; `require_role` composes on top for per-route authorisation.
- **Errors** — a central handler and `UnhandledErrorMiddleware` ensure clients always get structured JSON, never a stack trace.
- **Database** — Alembic owns the schema; the model registry test fails if a model is not registered for migrations.
- **Frontend** — Next.js App Router with an `(app)` route group behind `src/proxy.ts`, which redirects unauthenticated visitors to the login page and proxies `/api` to the backend.

## Project Structure

```
backend/
  app/
    auth/          sessions, passwords, rate limiting, login routes
    users/         staff accounts and roles
    catalog/       products, categories, suppliers
    customers/     customer records
    inventory/     stock levels and the movement ledger
    orders/        draft, confirm, cancel
    health/        liveness endpoint
    cli.py         create-admin, db-check
    config.py      settings from the environment
    errors.py      structured error responses
  migrations/      Alembic revisions
  tests/           API, service, concurrency and schema tests
frontend/
  src/
    app/           routes: login, products, orders (list, new, detail)
    components/    app shell, forms, lists, status badges
    lib/           API client, auth context, formatting, order helpers
    test/          fetch mocks, fixtures, render helpers
compose.yaml       db, db_test, migrate, api
.github/workflows/ backend and frontend CI
```

## Testing

Backend tests run in the uv container against the disposable `db_test` database (kept in `tmpfs`, never `inventory_dev`):

```bash
docker compose up -d db_test
```

Then run pytest through uv with `TEST_DATABASE_URL` pointing at `db_test`. Lint with ruff.

Frontend, from `frontend/`:

```bash
npm run lint
npm run typecheck
npm run test
npm run build
```

After changing the API, regenerate the typed client (backend must be running on port 8000):

```bash
npm run api:types
```

`src/lib/api/schema.d.ts` is committed.

The suite covers authentication and rate limiting, role enforcement per route, schema validation, the movement ledger, order lifecycle, concurrent stock and order operations, the CLI, CORS, error handling and the database guard.

## Continuous Integration

GitHub Actions runs on every pull request to `main`:

- **Backend** — ruff, pytest against a PostgreSQL 17 service, and a migration check
- **Frontend** — lint, typecheck, tests and build

## Production Notes

- Put a reverse proxy (Caddy or nginx) in front of Next.js that **overwrites** `X-Forwarded-For` with the connection address (nginx: `proxy_set_header X-Forwarded-For $remote_addr;`). Login rate limiting depends on the real client IP, and Next.js forwards whatever the client sends.
- Start uvicorn with `--proxy-headers` and set `FORWARDED_ALLOW_IPS` to the Next.js container's address or CIDR, never `*`.
- Never expose Next.js or the API directly to the internet.
- Serve over HTTPS so the session cookie is marked `Secure`.

## How to Review

1. **Authorisation** — sign in as `sales` and `warehouse` users and try each other's writes; expect `403`. See `test_orders_api.py`, `test_inventory_api.py`.
2. **Overselling** — confirm two orders for the same limited stock at once; exactly one wins. See `test_order_concurrency.py`.
3. **Ledger integrity** — record receipts, issues and adjustments and compare stock levels with the movement history.
4. **Order state rules** — try to edit a confirmed order, or confirm a cancelled one; both are rejected, and the `status_timestamps` constraint backs this up in the database.
5. **Login hardening** — exceed the attempt limit and observe the rate limit. See `test_login_rate_limit_api.py`.
6. **Test isolation** — point `TEST_DATABASE_URL` at the dev database and watch the guard refuse. See `test_database_guard.py`.
7. **Configuration hygiene** — no secrets are committed; real configuration comes from git-ignored `.env` files.

## Author

[Orgitogj](https://github.com/Orgitogj) on GitHub
