# FlowMetrics — Landing Page Tracking System

A production-ready, fully containerized multi-service system for A/B testing, real-time metrics tracking, feature toggles, and an admin dashboard — all orchestrated with Docker Compose.

> **One command to run everything:** `docker compose up --build`

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) (v20+ recommended)
- [Docker Compose](https://docs.docker.com/compose/install/) (included with Docker Desktop)

No other dependencies are required. All languages, libraries, and runtimes are installed inside the containers automatically.

---

## Architecture

```
┌──────────────┐      ┌──────────────────┐      ┌─────────────────┐
│  Landing Page│─────▶│  A/B Test Service │◀─────│  Admin App      │
│  (FastAPI)   │      │  (FastAPI)        │      │  (nginx + JS)   │
│  :8000       │      │  :8001            │      │  :3000          │
└──────┬───────┘      └──────────────────-┘      └────────┬────────┘
       │                                                  │
       │              ┌──────────────────┐                │
       └─────────────▶│ Metrics Service  │◀───────────────┘
                      │ (FastAPI)        │
                      │ :8002            │
                      └────────┬─────────┘
                               │
                      ┌────────▼─────────┐
                      │   PostgreSQL 16  │
                      │   :5432          │
                      └──────────────────┘
```

### Services

| Service | Tech Stack | Port | Purpose |
|---------|-----------|------|---------|
| **Landing Page** | Python FastAPI + vanilla HTML/CSS/JS | 8000 | User-facing page with variant-specific content |
| **A/B Test Service** | Python FastAPI + SQLAlchemy | 8001 | Experiment management, variant assignment, feature toggles |
| **Metrics Service** | Python FastAPI + SQLAlchemy | 8002 | Event ingestion and aggregated stats API |
| **Admin App** | nginx + vanilla JS + Chart.js | 3000 | Dashboard, feature toggles, experiment management |
| **PostgreSQL** | PostgreSQL 16 Alpine | 5432 | Shared relational database |

---

## Quick Start

```bash
# 1. Unzip the project (if downloaded as zip)
unzip landing-page-tracking.zip -d landing-page-tracking
cd landing-page-tracking

# 2. Build and start all services
docker compose up --build

# Or run in detached mode (background)
docker compose up --build -d
```

### Verify Everything Is Running

```bash
docker compose ps
```

All 5 containers should show `healthy` status.

### Access the Services

| Service | URL |
|---------|-----|
| **Landing Page** | [http://localhost:8000](http://localhost:8000) |
| **Admin Dashboard** | [http://localhost:3000](http://localhost:3000) |
| **A/B Test API (Swagger docs)** | [http://localhost:8001/docs](http://localhost:8001/docs) |
| **Metrics API (Swagger docs)** | [http://localhost:8002/docs](http://localhost:8002/docs) |

### Stop the System

```bash
# Stop all services
docker compose down

# Stop and remove all data (database volumes)
docker compose down -v
```

### What to Try

1. Visit the landing page — you'll be assigned to Variant A or B (different theme and copy)
2. Click around, submit the signup form — events are tracked automatically
3. Open the Admin Dashboard and see your events in the **Stats Dashboard** tab
4. Toggle features in the **Feature Toggles** tab (e.g. disable testimonials, change CTA text)
5. Reload the landing page to see changes take effect
6. Enable/disable experiments in the **Experiments** tab

---

## Dependencies

All dependencies are declared in configuration files and installed automatically during the Docker build. No manual installation is needed.

| Service | File | Key Dependencies |
|---------|------|-----------------|
| A/B Test Service | `ab-service/requirements.txt` | FastAPI, SQLAlchemy, psycopg2-binary, uvicorn, Pydantic |
| Metrics Service | `metrics-service/requirements.txt` | FastAPI, SQLAlchemy, psycopg2-binary, uvicorn, Pydantic |
| Landing Page | `landing-page/requirements.txt` | FastAPI, httpx, uvicorn, Pydantic |
| Admin App | CDN (no package manager) | Chart.js 4.4.1 (loaded via CDN in HTML) |
| Database | `db/init.sql` | PostgreSQL 16 (schema + seed data) |

### Running Without Docker (Development)

If you want to run a service locally outside Docker for development:

```bash
# Example: run the A/B Test Service locally
cd ab-service
pip install -r requirements.txt
DATABASE_URL="postgresql://flowmetrics:flowmetrics@localhost:5432/flowmetrics" \
  uvicorn app.main:app --host 0.0.0.0 --port 8001 --reload
```

> **Note:** You'll need Python 3.12+ and a running PostgreSQL instance with the schema from `db/init.sql`.

---

## Design Decisions

### A/B Test Assignment
- **Deterministic hashing** — `SHA-256(visitor_id + experiment_id)` ensures the same visitor always gets the same variant, without requiring pre-registration. Assignments are persisted to the database for auditability and to serve as a source of truth.
- When an experiment is **disabled**, the control variant (first in the list) is always returned without persisting an assignment.

### Service Communication
- The **landing page server** proxies all API calls to the A/B and Metrics services internally (server‑to‑server via Docker networking). The browser never communicates directly with backend services — no CORS configuration needed on the client path.
- The **admin app** uses nginx reverse‑proxy rules to route `/api/ab/*` and `/api/metrics/*` to the appropriate backend services.

### Feature Toggles
Three pre-seeded toggles demonstrate the system:
1. `show_testimonials` — Show/hide the testimonials section
2. `cta_text` — Override the call-to-action button text (via config JSON field)
3. `show_banner` — Show/hide a promotional banner with configurable message

### Database Design
- A single PostgreSQL instance with properly indexed tables. In production you would use separate databases per service for true data isolation; a shared instance is pragmatic for this demo.
- Tables are created by an init SQL script (`db/init.sql`) rather than ORM auto-creation, reflecting production migration practices.

### Technology Choices
- **FastAPI** — Type-safe, auto-documented, async-capable Python framework well suited for microservices.
- **SQLAlchemy ORM** — Industry-standard Python ORM with connection pooling and type-safe queries.
- **Vanilla JS for frontends** — No build step required; reduces Docker build complexity and demonstrates that framework choice should match project needs.
- **Chart.js** — Lightweight charting via CDN for the admin dashboard.
- **nginx** — Production-grade reverse proxy and static file server for the admin app.

---

## Configuration

Environment variables are defined in [docker-compose.yml](docker-compose.yml). Key settings:

| Variable | Default | Used By |
|----------|---------|---------|
| `DATABASE_URL` | `postgresql://flowmetrics:flowmetrics@postgres:5432/flowmetrics` | ab-service, metrics-service |
| `AB_SERVICE_URL` | `http://ab-service:8001` | landing-page |
| `METRICS_SERVICE_URL` | `http://metrics-service:8002` | landing-page |
| `POSTGRES_DB` | `flowmetrics` | postgres |
| `POSTGRES_USER` | `flowmetrics` | postgres |
| `POSTGRES_PASSWORD` | `flowmetrics` | postgres |

### Port Mapping

| Host Port | Container Port | Service |
|-----------|---------------|---------|
| 8000 | 8000 | Landing Page |
| 8001 | 8001 | A/B Test Service |
| 8002 | 8002 | Metrics Service |
| 3000 | 80 | Admin App (nginx) |
| 5432 | 5432 | PostgreSQL |

> If any port is already in use on your machine, update the left side of the port mapping in `docker-compose.yml` (e.g., `9000:8000`).

---

## Production Readiness

### What makes this production-ready

- **Health checks** — Every service exposes a `/health` endpoint; Docker Compose uses these for dependency ordering and container restarts.
- **Error handling** — All upstream HTTP calls use proper error handling with meaningful HTTP status codes (502/503 for upstream failures, 404 for missing resources, 409 for conflicts).
- **Input validation** — Pydantic schemas enforce type safety and constraints on all API inputs.
- **Security** — Docker containers run as non-root users; nginx adds security headers (X-Frame-Options, X-Content-Type-Options, X-XSS-Protection); server tokens are disabled.
- **Restart policies** — Services use `restart: unless-stopped` for resilience.
- **Database best practices** — Connection pooling (`pool_size=10`, `max_overflow=20`), `pool_pre_ping` for connection health, proper indexes on query-heavy columns, foreign key constraints with `ON DELETE CASCADE`.
- **Structured logging** — Timestamped log output with severity levels across all services.
- **Clean separation of concerns** — Each service has its own Dockerfile, dependencies, and codebase; models, routes, and database configuration are separated into distinct modules.
- **API documentation** — FastAPI auto-generates OpenAPI/Swagger docs at `/docs` for both backend services.
- **Deterministic builds** — Pinned dependency versions in `requirements.txt` ensure reproducible builds.

### What would be added for full production deployment

- **Database migrations** (Alembic) instead of init scripts
- **Authentication/authorization** on the admin app
- **Rate limiting** on public-facing endpoints
- **Observability** — structured JSON logging, distributed tracing (OpenTelemetry), Prometheus metrics
- **CI/CD pipeline** with automated tests
- **Secrets management** (Vault, AWS Secrets Manager) instead of environment variables
- **Horizontal scaling** with load balancers and service discovery
- **Database per service** for true microservice data isolation

---

## Project Structure

```
landing-page-tracking/
├── docker-compose.yml          # Orchestrates all services
├── README.md
├── db/
│   └── init.sql                # Database schema + seed data
├── ab-service/                 # Service 4: A/B Test Assignment
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app/
│       ├── main.py             # FastAPI routes
│       ├── models.py           # SQLAlchemy ORM models
│       └── database.py         # DB engine + session
├── metrics-service/            # Service 2: Metrics
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app/
│       ├── main.py
│       ├── models.py
│       └── database.py
├── landing-page/               # Service 1: Landing Page
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── app/
│   │   └── main.py
│   └── static/
│       ├── index.html
│       ├── styles.css
│       └── app.js
└── admin-app/                  # Service 3: Admin Dashboard
    ├── Dockerfile
    ├── nginx.conf
    └── static/
        ├── index.html
        ├── styles.css
        └── app.js
```

---

## API Reference

### A/B Test Service (:8001)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/experiments` | List all experiments |
| POST | `/api/experiments` | Create experiment |
| PUT | `/api/experiments/{id}` | Update experiment |
| DELETE | `/api/experiments/{id}` | Delete experiment |
| POST | `/api/assignments` | Get/create variant assignment |
| GET | `/api/feature-toggles` | List feature toggles |
| PUT | `/api/feature-toggles/{name}` | Update feature toggle |

### Metrics Service (:8002)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/events` | Ingest tracking event |
| GET | `/api/events` | List events (filterable) |
| GET | `/api/stats` | Aggregated statistics |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Port already in use | Change the host port in `docker-compose.yml` (e.g., `9000:8000`) |
| Container not healthy | Run `docker compose logs <service-name>` to check logs |
| Database connection errors | Ensure postgres container is healthy: `docker compose ps` |
| Stale data after code changes | Rebuild: `docker compose up --build` |
| Clean slate needed | `docker compose down -v` to remove volumes, then rebuild |

---

## License

This project is provided as a technical demonstration.
