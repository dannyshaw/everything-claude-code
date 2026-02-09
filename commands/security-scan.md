---
description: Run security scans (semgrep, bandit, trufflehog) on the Edrolo codebase
---

# Security Scan

Run the Edrolo security scanning tools locally. These are the same tools that run in CI.

## Quick Scan (Python files only)

```bash
# Bandit - Python security linter (fast, ~10s)
bandit --recursive --exit-zero tod_django/

# Bandit on specific file/directory
bandit --recursive --exit-zero tod_django/schools/
```

## Full Scan

```bash
# Semgrep - Pattern-based security scanning (~30s-2min)
semgrep scan --config=auto .

# Semgrep on specific directory
semgrep scan --config=auto tod_django/

# Semgrep with specific ruleset
semgrep scan --config=p/python .
semgrep scan --config=p/django .
semgrep scan --config=p/security-audit .
```

## Secrets Detection

```bash
# Trufflehog - Find secrets in code (fast)
trufflehog filesystem . --no-update --results=verified

# Trufflehog on git history (slower, thorough)
trufflehog git file://. --no-update --results=verified
```

## Docker-based Scan (matches CI exactly)

If you have Docker and want to run the exact CI tools:

```bash
cd secops/docker
docker-compose run --rm toolbox bandit --recursive --exit-zero /app
docker-compose run --rm toolbox semgrep scan /app
docker-compose run --rm toolbox trufflehog filesystem /app --no-update
```

## What Each Tool Catches

| Tool | Purpose | Speed |
|------|---------|-------|
| **Bandit** | Python-specific security issues (SQL injection, hardcoded passwords, etc.) | Fast |
| **Semgrep** | Pattern-based scanning, OWASP rules, framework-specific issues | Medium |
| **Trufflehog** | Hardcoded secrets, API keys, credentials | Fast |

## When to Run

- Before committing security-sensitive code
- When adding new API endpoints
- When handling authentication/authorization
- Before PRs touching sensitive areas
- After adding new dependencies

## Arguments

If `$ARGUMENTS` provided:
- `quick` or `bandit`: Run bandit only
- `full` or `semgrep`: Run semgrep
- `secrets` or `trufflehog`: Run trufflehog
- Path: Run all tools on that path
- No args: Show this help

## CI Reference

These tools run in CI via `.buildkite/pipeline.ci.yml` in the "Security Checks" group.
Skip in CI with `[skip-security-tests]` prefix in commit message.
