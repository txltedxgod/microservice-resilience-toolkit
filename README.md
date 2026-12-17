# microservice-resilience-toolkit

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/microservice-resilience-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/microservice-resilience-toolkit/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Thread-safe resilience primitives in **Python** (`CircuitBreaker` with sliding window, `RetryPolicy` with full jitter, `Bulkhead`, `TokenBucketRateLimiter`) with a **FastAPI** demo sidecar (`resilience/api.py`).

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `3` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
CONTRIBUTING.md
Dockerfile
Makefile
SECURITY.md
docker-compose.yml
pyproject.toml
requirements.txt
resilience/ (__init__.py, api.py, circuit_breaker.py, patterns.py)
tests/ (test_cb.py, test_circuit_breaker.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn resilience.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `GET /api/v1/proxy/test`
- `GET /api/v1/breaker/stats`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
