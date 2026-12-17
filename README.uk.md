# microservice-resilience-toolkit

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/microservice-resilience-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/microservice-resilience-toolkit/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Потокобезпечні примітиви відмовостійкості на **Python** (`CircuitBreaker` зі змінним вікном, `RetryPolicy` із full jitter, `Bulkhead`, `TokenBucketRateLimiter`) та демонстраційний API-сервіс на **FastAPI** (`resilience/api.py`).

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `3` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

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

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn resilience.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `GET /api/v1/proxy/test`
- `GET /api/v1/breaker/stats`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
