# User CRUD API with Monitoring (Docker Compose)

A multi-container application orchestrated with **Docker Compose**: a FastAPI CRUD service backed by
PostgreSQL, instrumented with **Prometheus** metrics and visualized in **Grafana**. The goal is to
practice multi-service orchestration and a basic observability stack.

**Stack:** FastAPI · PostgreSQL 13 · Prometheus · Grafana · Docker Compose

## Architecture

Four services on a shared `backend` network (`user-crud-monitoring/docker-compose.yml`):

| Service | Image / Build | Port | Role |
|---|---|---|---|
| `api` | FastAPI (built from `app/Dockerfile`) | 8000 | User CRUD API + `/metrics` endpoint |
| `postgres` | `postgres:13` | 5432 | Persistent storage (named volume `postgres_data`) |
| `prometheus` | `prom/prometheus` | 9090 | Scrapes the API's `/metrics` |
| `grafana` | `grafana/grafana-oss` | 3000 | Dashboards over Prometheus (volume `grafana_data`) |

The API exposes a Prometheus `Counter` (`user_created`) that increments on each user creation, served
at `/metrics` and scraped by Prometheus.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/users` | List users |
| `POST` | `/users?name=<name>&age=<age>` | Create a user (increments the `user_created` metric) |
| `GET` | `/metrics` | Prometheus metrics exposition |

## How to run

```bash
cd user-crud-monitoring
docker compose up --build
```

Then open:
- API docs: <http://localhost:8000/docs>
- Prometheus: <http://localhost:9090>
- Grafana: <http://localhost:3000> (default login `admin` / `admin`)

In Grafana, add Prometheus (`http://prometheus:9090`) as a data source and build a panel over the
`user_created` metric.

## Project structure

```
user-crud-monitoring/
├── docker-compose.yml        # api + postgres + prometheus + grafana
├── app/
│   ├── Dockerfile
│   ├── main.py               # FastAPI CRUD + Prometheus counter + /metrics
│   ├── models.py             # SQLAlchemy User model
│   ├── database.py           # engine / session
│   └── requirements.txt
└── prometheus/
    └── prometheus.yml        # scrape config
```

> The database credentials in `docker-compose.yml` (`user` / `password`) are throwaway local-lab
> values; use secrets/environment variables for any real deployment.

---
**Course:** Networks & Infrastructure (REI) — Data Engineering & AI, Universidad Autónoma de Occidente.
