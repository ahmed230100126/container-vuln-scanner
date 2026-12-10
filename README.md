# Container Vulnerability Scanner

A lab-oriented container security platform that queues image scans, executes Aqua Trivy in a dedicated worker, stores normalized results in PostgreSQL, and presents risk and compliance summaries through a FastAPI API and React dashboard.

## Engineering highlights

- Asynchronous FastAPI and SQLAlchemy data layer
- Idempotent scan requests with configurable result caching
- Explicit scan state machine: pending, pulling, scanning, parsing, completed, or failed
- Trivy subprocess execution without a shell, with timeouts and error classification
- Severity-weighted risk scoring and fixability metrics
- PostgreSQL-backed history, trends, audit events, and dashboard aggregates
- Docker Compose development stack and Kubernetes deployment examples
- Unit and API tests with isolated test database fixtures

## Architecture

```text
React dashboard ──► FastAPI ──► PostgreSQL
                       │             ▲
                       ▼             │
                   scan queue ──► Trivy worker
```

The worker polls pending jobs, invokes Trivy with an argument list (`shell=False`), parses its JSON report, and commits normalized vulnerability records and scan metrics.

## Local development

Requirements: Docker with Compose. Trivy is installed in the backend image.

```bash
cp .env.example .env
```

Replace the example database password in `.env`, including the URL-encoded value inside `DATABASE_URL`, then run:

```bash
docker compose up --build
```

- Dashboard: `http://localhost:5173`
- API documentation: `http://localhost:8000/docs`
- Health endpoint: `http://localhost:8000/health`

Run the test suite in a Python 3.11 environment with:

```bash
pip install -r requirements.txt
pytest
```

## Kubernetes notes

The manifests under `k8s/` reference three externally created Secrets: `postgres-secrets`, `api-secrets`, and `worker-secrets`. No credential values are stored in this repository. See [k8s/README.md](k8s/README.md) for the creation flow and deployment order.

## Current security boundary

This is a portfolio prototype, not an Internet-facing service. The API does not yet implement authentication or authorization. Keep it on an isolated development network and add an identity layer, registry credential isolation, request quotas, TLS, and a deployment threat model before production use. Mounting a host Docker socket is intentionally disabled.

See [SECURITY.md](SECURITY.md).

## Useful starting points

- `app/main.py` — API, middleware, health checks, and endpoints
- `app/services.py` — scan orchestration and result queries
- `app/worker.py` — Trivy execution and state transitions
- `app/models.py` — database entities and enums
- `tests/` — API and worker behavior
- `k8s/` — namespace, workload, storage, ingress, HPA, and Argo CD examples
