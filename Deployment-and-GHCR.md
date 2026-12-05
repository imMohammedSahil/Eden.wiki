# Deployment and GHCR

## Container Packages (GHCR)

Pre-built images are published automatically from `main` and release tags via `.github/workflows/docker-publish.yml`:

| Service | Registry Image | Dockerfile |
|---|---|---|
| Backend | `ghcr.io/immohammedsahil/eden-backend:latest` | `backend/Dockerfile` |
| Frontend | `ghcr.io/immohammedsahil/eden-frontend:latest` | `frontend/Dockerfile` |

```bash
docker pull ghcr.io/immohammedsahil/eden-backend:latest
docker pull ghcr.io/immohammedsahil/eden-frontend:latest
```

---

## Environment Variables

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Primary Google Gemini API key |
| `SECRET_KEY` | Django cryptographic secret key |
| `DEBUG` | `True` for local dev, `False` for production |
| `CELERY_BROKER_URL` | Redis broker URI (default `redis://localhost:6379/0`) |
| `HUGGINGFACE_API_KEY` | Optional tertiary LLM fallback token |
| `DATABASE_URL` | Optional PostgreSQL DSN (defaults to SQLite locally) |

---

## Local Development Setup

```bash
# Terminal 1 — Redis broker
docker compose up -d redis

# Terminal 2 — Django REST API
cd backend
python -m venv venv
# Windows: venv\Scripts\activate | macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

# Terminal 3 — Celery worker
cd backend
python -m celery -A core worker --loglevel=info --pool=solo   # omit --pool=solo on Linux/macOS

# Terminal 4 — React frontend
cd frontend
npm ci
npm run dev
```

---

## Automated Quality and Security Workflows

| Workflow / Config | Purpose |
|---|---|
| `.github/workflows/ci.yml` | Flake8 syntax checks, `python manage.py check`, Vite production build |
| `.github/workflows/docker-publish.yml` | Multi-service container builds pushed to GHCR |
| `.github/workflows/codeql.yml` | CodeQL static analysis for Python and JavaScript/TypeScript |
| `.github/dependabot.yml` | Automated dependency updates for `pip`, `npm`, `docker`, and `github-actions` |
| `render.yaml` + `backend/build.sh` | Render cloud deployment and database migration configuration |
