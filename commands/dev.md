---
description: Start development servers for local development
---

# Development Servers

Start local development servers for Edrolo.

## Frontend Dev Server

```bash
cd frontend

# Start all dev servers (via Turbo)
pnpm dev

# Start specific app only
pnpm --filter teacher dev      # Teacher portal (default: 3000)
pnpm --filter admin dev        # Admin portal
pnpm --filter student dev      # Student portal
pnpm --filter staff dev        # Staff portal

# Start with custom port
pnpm --filter teacher dev -- --port 3001

# Start multiple apps
pnpm --filter teacher --filter admin dev
```

## Backend Dev Server

```bash
# Start Django development server
python manage.py runserver

# Start on specific port
python manage.py runserver 8000

# Start with specific settings
DJANGO_SETTINGS_CLASS=DevSettings python manage.py runserver

# Start with auto-reload on all interfaces (for Docker)
python manage.py runserver 0.0.0.0:8000
```

## Celery Workers

```bash
# Start Celery worker
celery -A tod_django worker -l info

# Start with specific queues
celery -A tod_django worker -l info -Q default,high_priority

# Start Celery beat (scheduler)
celery -A tod_django beat -l info

# Start worker + beat together (development only)
celery -A tod_django worker -B -l info
```

## Docker Development

```bash
# Start all services
docker-compose up

# Start in background
docker-compose up -d

# Start specific services
docker-compose up backend frontend

# View logs
docker-compose logs -f backend

# Rebuild and start
docker-compose up --build
```

## Full Stack Development

Start everything needed for local development:

```bash
# Terminal 1: Backend
python manage.py runserver

# Terminal 2: Celery (if needed)
celery -A tod_django worker -l info

# Terminal 3: Frontend
cd frontend && pnpm dev
```

## Environment Setup

```bash
# Activate Python virtualenv
source .venv/bin/activate

# Load environment variables
source .env  # or use direnv

# Verify Django settings
python manage.py diffsettings
```

## Arguments

If `$ARGUMENTS` is provided:
- `frontend` or `fe`: Start frontend dev server
- `backend` or `be`: Start Django dev server
- `celery`: Start Celery worker
- App name: Start that specific frontend app
- No args: Show this help
