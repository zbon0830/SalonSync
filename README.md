# SalonSync

Structured color-formula notetaking for professional hairstylists.
Stylists record the brand, shades, developer, and timing behind every
client color service — searchable and shareable
to a moderated community feed.

**Course:** CEN 3031 — Fall 2026, Section 10706

## Team Members

- Anxhela Nano — Product Manager / Developer
- Zachary Bon — Scrum Master / Developer
- Guilherme Da Silva Anton — Developer
- Kaden Jones — Developer · Testing & CI

## Tech Stack

React · Python/Flask · PostgreSQL · GitHub Actions (CI)

## Project Status

✅ All 13 user stories are complete. See the [Sprint Board](https://github.com/users/zbon0830/projects/1/views/2).

## Getting Started

You'll need Python 3.12+, Node.js 24, and Docker (for Postgres).

### 1. Start the database

```bash
docker compose up -d
```

### 2. Run the backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
flask db upgrade
flask seed
flask run
```

On Windows, activate the venv with `.venv\Scripts\activate` and use `copy` instead of `cp`.

`flask seed` loads demo data: 3 stylist accounts, 1 moderator, and 192 formula notes. The logins are in `backend/app/seed.py`.

The API runs at http://localhost:5000 — check http://localhost:5000/api/health to make sure it's up.

### 3. Run the frontend

In a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173.

### Run the tests

The tests use a separate `salonsync_test` database. Create it once:

```bash
docker compose exec db createdb -U salonsync salonsync_test
```

Then run:

```bash
cd backend
pytest
```
