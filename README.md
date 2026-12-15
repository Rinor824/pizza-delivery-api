# Pizza Delivery API

Backend service for a fictional pizza delivery company ("1337 Pizza"). It exposes a REST API to manage pizza types, toppings, sauces, doughs, beverages, users and orders, and comes with a Preact frontend, automated tests and a CI/CD pipeline.

## Features
- REST API with versioned endpoints (`/v1`)
- Relational database with migrations
- Unit, integration and service tests with coverage reports
- Static analysis, type checking and code quality gates
- CI/CD pipeline with Docker-based deployment
- Preact + TypeScript frontend

## Repository structure
- [`app`](app): service source code (API, database, migrations)
- [`tests`](tests): unit, integration and service tests
- [`doc`](doc): documentation (domain model, coding conventions, testing, CI/CD strategy)
- [`infra`](infra): build and deployment artefacts
- [`pizza_1337_preact`](pizza_1337_preact): frontend

## Tech stack
Python · FastAPI · SQLAlchemy · Alembic · PostgreSQL · pytest · Tavern · mypy · Ruff · SonarQube · Docker · GitLab CI · Preact · TypeScript

## Getting started
```bash
docker compose up -d
uv sync
uv run uvicorn app.main:app --reload
```
See [doc/local_dev_setup](doc/local_dev_setup) for details.

---
Team project (5 students) from the course *Software Engineering* at Darmstadt University of Applied Sciences.
