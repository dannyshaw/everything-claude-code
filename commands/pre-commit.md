---
description: Run pre-commit hooks for code quality checks
---

# Pre-commit Hooks

Run pre-commit hooks to ensure code quality before committing.

## Usage

```bash
# Run all pre-commit hooks on staged files
pre-commit run

# Run on all files (not just staged)
pre-commit run --all-files

# Run specific hook
pre-commit run ruff --all-files
pre-commit run black --all-files
pre-commit run prettier --all-files

# Run on specific files
pre-commit run --files tod_django/schools/views.py

# Install hooks (run once after cloning)
pre-commit install

# Update hooks to latest versions
pre-commit autoupdate

# Skip hooks for emergency commits (use sparingly!)
git commit --no-verify -m "emergency fix"
```

## Common Hooks

Typical pre-commit hooks in Edrolo:

| Hook | Purpose |
|------|---------|
| `ruff` | Python linting and formatting |
| `black` | Python code formatting |
| `prettier` | Frontend code formatting |
| `eslint` | Frontend linting |
| `mypy` | Python type checking |
| `check-yaml` | YAML syntax validation |
| `check-json` | JSON syntax validation |
| `trailing-whitespace` | Remove trailing whitespace |
| `end-of-file-fixer` | Ensure files end with newline |

## When Hooks Fail

If pre-commit fails:

1. **Auto-fixed files**: Stage the changes and try again
   ```bash
   git add -u
   pre-commit run
   ```

2. **Manual fixes needed**: Review the error output and fix issues

3. **False positive**: Skip specific hook (document why)
   ```bash
   SKIP=hook-name pre-commit run
   ```

## Arguments

If `$ARGUMENTS` provided, run that specific hook:

```bash
pre-commit run $ARGUMENTS --all-files
```

Otherwise run all hooks on staged files:

```bash
pre-commit run
```
