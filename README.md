# Zorva

College placement intelligence platform: company data, interview questions, real interview experiences, and an AI placement assistant.

## Stack
- Backend: FastAPI + SQLAlchemy + Postgres (`app/`)
- Frontend: React + Vite (`frontend/`)
- Auth: JWT (`pwdlib` + PyJWT), optional admin via `ADMIN_EMAILS`
- AI: Google Gemini (`google-genai`)

## Local setup

### 1) Backend
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # fill values
uvicorn app.main:app --reload
```
API: `http://127.0.0.1:8000` (docs at `/docs`, health at `/health`).

### 2) Frontend
```bash
cd frontend
npm ci
# optional: point to a non-default backend
# echo "VITE_API_BASE_URL=http://127.0.0.1:8000" > .env
npm run dev
```
App: `http://127.0.0.1:5173`.

## Environment variables
See `.env.example`. Required:
- `DATABASE_URL` — Postgres URL (`postgres://...` / `postgresql://...` are auto-normalized)
- `AUTH_SECRET_KEY` — long random secret for JWT signing
- `GOOGLE_API_KEY` — Gemini API key (for `/ai-assistant`)

Recommended:
- `FRONTEND_ORIGIN` — deployed frontend origin(s), comma-separated (CORS)
- `ADMIN_EMAILS` — comma-separated emails granted admin access

Frontend:
- `VITE_API_BASE_URL` — backend base URL (defaults to `http://127.0.0.1:8000`)

## Data / seeding
On startup the app ensures the schema and seeds empty tables from `data/` (`companies_seed.json`, `interview_questions.jsonl`, `interview_experiences.jsonl`, etc.). Seeding is idempotent (skips non-empty tables).

## Deploy
- Backend: Docker (`Dockerfile`) or `Procfile` (Render/Railway-style). Set env vars above; expose `$PORT`.
- Frontend: Vercel/Netlify from `frontend/` (`npm run build`, output `dist`), set `VITE_API_BASE_URL` to the backend URL.
- CORS: set `FRONTEND_ORIGIN` to the frontend URL (Vercel preview domains are also allowed by default).

## Checks
```bash
python -m py_compile app/main.py app/database.py app/models.py
cd frontend && npm run lint && npm run build
```
