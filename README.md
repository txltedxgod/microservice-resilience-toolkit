# microservice-resilience-toolkit

[English](README.md) · [Українська](README.uk.md)

Thread-safe resilience primitives in **Python** (`CircuitBreaker` with sliding window, `RetryPolicy` with full jitter, `Bulkhead`, `TokenBucketRateLimiter`) with a **FastAPI** demo sidecar (`resilience/api.py`).

---

## Quick Start

```bash
pip install -r requirements.txt
uvicorn resilience.api:app --reload --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
