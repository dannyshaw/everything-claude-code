---
description: Run Django backend tests with correct settings
---

# Backend Tests

Run Django/pytest tests for the Edrolo backend.

## Usage

```bash
# Run all backend tests
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/

# Run specific app tests
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/schools/tests/ -v

# Run specific test file
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/schools/tests/test_views.py -v

# Run specific test class or function
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/schools/tests/test_views.py::TestSchoolAPI -v
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/schools/tests/test_views.py::TestSchoolAPI::test_list_schools -v

# Run with coverage
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/ --cov=tod_django --cov-report=html

# Run tests matching a pattern
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/ -k "test_create"

# Run failed tests only (after a previous run)
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/ --lf

# Run tests in parallel (requires pytest-xdist)
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/ -n auto
```

## Critical

**ALWAYS use `DJANGO_SETTINGS_CLASS=TestSettings`** - this ensures:
- SQLite test database (fast)
- Test-specific configurations
- No side effects on development data

## Arguments

If `$ARGUMENTS` is provided, run tests for that specific path or pattern:

```bash
DJANGO_SETTINGS_CLASS=TestSettings pytest $ARGUMENTS -v
```

If no arguments, run all tests:

```bash
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/ -v
```
