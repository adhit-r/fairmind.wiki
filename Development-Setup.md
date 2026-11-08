# Getting Started

## Prerequisites

- Python 3.11+ and [uv](https://docs.astral.sh/uv/)
- Node.js 20+ and npm
- PostgreSQL (the backend is PostgreSQL only)
- Git

## 1. Clone

```bash
git clone https://github.com/<your-username>/fairmind.git
cd fairmind
git remote add upstream https://github.com/adhit-r/fairmind.git
```

## 2. Backend

```bash
cd apps/backend
cp config/env.example .env
# set DATABASE_URL in .env to a PostgreSQL URL you own
uv sync
uv run python scripts/setup_db.py          # create the schema and load reference data
uv run fastapi dev api/main.py             # or: uv run uvicorn api.main:app --reload --port 8000
```

`setup_db.py` is safe to re-run. `uv run python scripts/setup_db.py verify` checks the schema without changing it. It loads reference data only; users and organizations come from signing up in the app.

The API docs are at http://localhost:8000/docs.

## 3. Frontend

In a second terminal:

```bash
cd apps/frontend
echo "BACKEND_INTERNAL_URL=http://localhost:8000" > .env.local
npm install
npm run dev
```

The app runs at http://localhost:1111. Create an account on the register page and sign in.

## 4. Tests

```bash
# Backend: needs a PostgreSQL server the tests may create and drop databases on
cd apps/backend
FAIRMIND_TEST_POSTGRES_URL=postgresql://... uv run pytest

# Frontend (run `npx playwright install` once first)
cd apps/frontend
npm run test
```

Never point `FAIRMIND_TEST_POSTGRES_URL` or a test run at a production database.

## Next steps

- Read [[Architecture]] for the layout.
- Check [[Feature-Status]] before you build on a page, because some older pages call endpoints that do not exist.
- See [[Contributing]] to pick up an issue.
