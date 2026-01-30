---
description: Build the frontend and backend applications
---

# Build Commands

Build commands for Edrolo applications.

## Frontend Build

```bash
cd frontend

# Build all packages (production)
pnpm build

# Build specific app
pnpm --filter teacher build
pnpm --filter admin build
pnpm --filter student build
pnpm --filter staff build

# Build with Turbo caching
pnpm turbo build

# Build affected packages only (CI optimization)
pnpm turbo build --filter=...[origin/main]

# Clean build (removes cache)
pnpm clean && pnpm build
```

## Backend Build

```bash
# Collect static files for production
python manage.py collectstatic --noinput

# Check for Django issues
python manage.py check

# Check for migration issues
python manage.py makemigrations --check --dry-run

# Create new migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate
```

## Docker Build

```bash
# Build backend Docker image
docker build -t edrolo-backend -f docker/Dockerfile.backend .

# Build frontend Docker image
docker build -t edrolo-frontend -f docker/Dockerfile.frontend .

# Build with docker-compose
docker-compose build

# Build specific service
docker-compose build backend
docker-compose build frontend
```

## Type Checking

```bash
# Frontend TypeScript
cd frontend && pnpm typecheck

# Backend Python (mypy)
mypy tod_django/

# Backend Python (pyright)
pyright tod_django/
```

## CI Build Steps

Typical CI build sequence:

```bash
# 1. Install dependencies
pnpm install --frozen-lockfile  # Frontend
pip install -r requirements.txt  # Backend

# 2. Lint and format check
pnpm lint
pnpm format:check
ruff check tod_django/
ruff format --check tod_django/

# 3. Type check
pnpm typecheck
mypy tod_django/

# 4. Run tests
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/
pnpm test

# 5. Build
pnpm build
```

## Arguments

If `$ARGUMENTS` is provided:
- `frontend`: Build frontend only
- `backend`: Run Django checks and collectstatic
- App name (teacher, admin, etc.): Build that specific app
- No args: Build all
