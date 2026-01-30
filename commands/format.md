---
description: Format code with Prettier (frontend) and Ruff/Black (backend)
---

# Code Formatting

Format code across the Edrolo codebase.

## Frontend (Prettier)

```bash
cd frontend

# Format all frontend files
pnpm format

# Format specific file
pnpm prettier --write src/components/SchoolCard/SchoolCard.tsx

# Check formatting without fixing (CI mode)
pnpm format:check

# Format specific app
pnpm --filter teacher format

# Format with specific extensions
pnpm prettier --write "**/*.{ts,tsx,js,jsx,json,css,md}"
```

## Backend (Ruff/Black)

```bash
# Format Python files with Ruff (preferred)
ruff format tod_django/

# Format specific file
ruff format tod_django/schools/views.py

# Check formatting without fixing
ruff format --check tod_django/

# If using Black instead
black tod_django/
black --check tod_django/  # Check only
```

## Linting

```bash
# Frontend ESLint
cd frontend
pnpm lint          # Check
pnpm lint:fix      # Auto-fix

# Backend Ruff linting
ruff check tod_django/
ruff check --fix tod_django/  # Auto-fix

# Backend Flake8 (if used)
flake8 tod_django/
```

## Full Format (Both)

To format everything:

```bash
# Backend
ruff format tod_django/
ruff check --fix tod_django/

# Frontend
cd frontend && pnpm format && pnpm lint:fix
```

## Arguments

If `$ARGUMENTS` provided:
- Python file (.py): `ruff format $ARGUMENTS`
- TypeScript/React file (.ts/.tsx): `cd frontend && pnpm prettier --write $ARGUMENTS`
- No args: Format all
