---
description: Run frontend tests with Vitest
---

# Frontend Tests

Run TypeScript/React tests using Vitest in the Turbo monorepo.

## Usage

```bash
# Navigate to frontend directory first
cd frontend

# Run all frontend tests
pnpm test

# Run tests for specific app
pnpm --filter teacher test
pnpm --filter admin test
pnpm --filter student test
pnpm --filter staff test

# Run tests for specific library
pnpm --filter @edrolo/shared-hooks test
pnpm --filter @edrolo/shared-components test
pnpm --filter @edrolo/api-client test

# Run tests in watch mode (for development)
pnpm test -- --watch

# Run tests with coverage
pnpm test -- --coverage

# Run specific test file
pnpm --filter teacher test src/components/SchoolCard/SchoolCard.test.tsx

# Run tests matching a pattern
pnpm test -- --grep "SchoolCard"

# Run tests and update snapshots
pnpm test -- --update
```

## Turbo Commands

```bash
# Run tests across all packages (uses Turbo caching)
pnpm turbo test

# Run tests for affected packages only
pnpm turbo test --filter=...[origin/main]
```

## Arguments

If `$ARGUMENTS` is provided:
- If it's an app/lib name, run tests for that package
- If it's a file path, run that specific test file

```bash
cd frontend && pnpm test $ARGUMENTS
```
