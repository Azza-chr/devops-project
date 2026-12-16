# DevOps API

A small REST API built with FastAPI, used to practice DevOps end to end:
containerization, CI/CD, observability, security scans and Kubernetes.

## Features

- REST API (under 150 lines) with a health check, items routes and an error route
- Prometheus metrics on `/metrics` (request count, latency histogram)
- Structured JSON logs for every request and error
- Distributed tracing with OpenTelemetry and Jaeger
- Docker image published on Docker Hub
- CI/CD with GitHub Actions: tests, SAST (Bandit), DAST (OWASP ZAP), image publishing
- Kubernetes manifests (minikube)

## API endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Health check, returns `{"status":"ok"}` |
| GET | `/items` | List all items |
| POST | `/items` | Create an item (`name`, `price`), returns 201 |
| GET | `/items/{item_id}` | Get one item (404 if unknown) |
| GET | `/error` | Raises an error on purpose (500), to test error logs and metrics |
| GET | `/metrics` | Prometheus metrics |

Examples:

```bash
curl http://localhost:8000/health
curl -X POST http://localhost:8000/items -H "Content-Type: application/json" -d '{"name":"book","price":12.5}'
curl http://localhost:8000/items/1
curl http://localhost:8000/items/99   # 404
curl http://localhost:8000/error      # 500
```

Interactive documentation (Swagger UI): http://localhost:8000/docs

## Run locally

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows (Linux/macOS: source .venv/bin/activate)
pip install -r requirements.txt
uvicorn app.main:app --port 8000
```

Run the tests:

```bash
pytest
```

Tracing is disabled by default. It only starts when the environment variable
`OTEL_EXPORTER_OTLP_ENDPOINT` is set (Docker Compose sets it for you).

## Run with Docker

Pull the published image:

```bash
docker run -p 8000:8000 azzaaaa/devops-api:latest
```

Or build it yourself:

```bash
docker build -t devops-api .
docker run -p 8000:8000 devops-api
```

## Run with Docker Compose (API + Prometheus + Grafana + Jaeger)

```bash
docker compose up -d --build
```

| Service | URL |
|---|---|
| API | http://localhost:8000 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3001 |
| Jaeger (traces) | http://localhost:16686 |

Stop everything with `docker compose down`.

In Grafana, add Prometheus as a data source (URL `http://prometheus:9090`), then import
`observability/grafana-dashboard.json` (Dashboards > New > Import).

## Observability

- **Metrics**: `/metrics` exposes `http_requests_total` and `http_request_duration_seconds`.
  Prometheus scrapes them (`observability/prometheus.yml`). Labels use the route template
  (`/items/{item_id}`), which keeps the number of series small.
- **Dashboard**: three Grafana panels: requests per second, errors (4xx and 5xx),
  95th percentile latency.
- **Logs**: one JSON line per request with `request_id`, `method`, `path`, `status`,
  `duration_ms` and `trace_id`. Unhandled errors are logged with the stack trace.
- **Tracing**: OpenTelemetry instruments FastAPI automatically and exports spans to Jaeger.
  The `POST /items` route adds a custom span (`create_item`). Open Jaeger and pick the
  service `devops-project-api` to see the traces. The `trace_id` in the logs links a log
  line to its trace.

## CI/CD

The workflow `.github/workflows/ci.yml` runs on every push and pull request to `main`:

1. `test`: runs `pytest`
2. `sast`: runs Bandit on the code (report kept as an artifact)
3. `docker`: builds the image, and publishes it to Docker Hub on `main`
4. `dast`: starts the API and scans it with OWASP ZAP (report kept as an artifact)

Required GitHub secrets: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`.

## Kubernetes (minikube)

```bash
minikube start --driver=docker
kubectl apply -f k8s/
kubectl get pods
kubectl port-forward service/devops-api 18000:8000
curl http://localhost:18000/health
```

The Deployment runs 2 replicas of `azzaaaa/devops-api:latest` with readiness and liveness
probes on `/health`, and CPU and memory limits. The Service is of type NodePort.
Tracing is off in Kubernetes (no OTLP endpoint is configured there).

## Security

- **SAST**: Bandit scans the code on every push. Result: no issue found.
- **DAST**: OWASP ZAP API scan against the running API. Result: 0 High, 0 Medium,
  5 Low, 3 Informational alerts.
- Secrets are stored in GitHub Secrets, never in the code.
- The container runs as a non-root user (`appuser`).

## Project structure

```
app/             API source code and tracing setup
tests/           pytest tests
observability/   Prometheus config and Grafana dashboard
k8s/             Kubernetes manifests
evidence/        scan reports and screenshots
.github/workflows/ci.yml
Dockerfile
docker-compose.yml
```