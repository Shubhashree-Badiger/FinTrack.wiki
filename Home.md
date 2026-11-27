# FinTrack

FinTrack is a personal finance app for recording expenses, setting monthly category budgets, tracking savings goals, and reviewing spending reports. It supports manual entry and CSV imports of bank statements. Amounts are displayed in Indian rupees (₹).

## Contents

- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Data Model](Data-Model)
- [CSV Import](CSV-Import)
- [Testing and Deployment](Testing-and-Deployment)

## Features

- Sign up, sign in, and shared demo access
- Create, edit, delete, and browse monthly expenses
- Set category budgets independently for each month
- Get budget statuses and alerts:
  - **On track:** more than 10% remains
  - **Almost out:** 10% or less remains, but spending has not exceeded the budget
  - **Over budget:** spending is greater than the budget
  - **No budget:** no budget is configured for that category
- Preview and import CSV transactions, with duplicate detection
- View monthly totals, category comparisons, and a 12-month spending trend
- Create savings goals and record contributions
- Install the frontend as a progressive web app

## Technology

- **Frontend:** React 18, Vite, JavaScript, CSS, Recharts
- **Backend:** Python 3.11, FastAPI, Pydantic, Uvicorn
- **Persistence:** SQLAlchemy 2.x and PostgreSQL 16
- **Local orchestration:** Docker Compose

## Run locally

From the repository root:

```bash
cp .env.example .env
docker compose up --build
```

Open the app at `http://localhost:8000`. Interactive API documentation is at `http://localhost:8000/docs`; the health endpoint is `http://localhost:8000/health`.

The Compose configuration starts PostgreSQL and the combined app container. The app container builds the React frontend and serves it from FastAPI.

## Important configuration

Set a strong, unique `SECRET_KEY` when deploying. The `.env.example` values are intended for local development. Docker Compose persists database data in the `db_data` volume; `docker compose down -v` removes that volume and its data.

## Project map

```text
backend/
  app/
    main.py       FastAPI app, route registration, error handling, static UI
    auth.py       Bearer-token user dependency
    security.py   Password hashing and signed tokens
    models/       SQLAlchemy database models
    schemas/      Request and response validation
    routers/      HTTP endpoints
    services/     Business logic for finance features
  tests/          API and service tests
  seed.py         Schema setup and demo account data

frontend/
  src/
    App.jsx       Session, navigation, shared app shell
    api.js        API client and browser session storage
    pages/        Landing, dashboard, expenses, budgets, reports, goals, import
    components/   Forms, alerts, charts, lists, and shared UI
    styles.css    Responsive styling
  public/         PWA manifest, service worker, and icons

Dockerfile        Builds the frontend and packages it with the API
docker-compose.yml
render.yaml
```