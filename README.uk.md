# microservice-resilience-toolkit

[English](README.md) · [Українська](README.uk.md)

Потокобезпечні примітиви відмовостійкості на **Python** (`CircuitBreaker` зі змінним вікном, `RetryPolicy` із full jitter, `Bulkhead`, `TokenBucketRateLimiter`) та демонстраційний API-сервіс на **FastAPI** (`resilience/api.py`).

---

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn resilience.api:app --reload --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
