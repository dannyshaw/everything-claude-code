---
description: Common pnpm commands for the frontend monorepo
---

# pnpm Commands

Common pnpm commands for the Edrolo frontend Turbo monorepo.

## Setup

```bash
cd frontend

# Install all dependencies
pnpm install

# Clean install (removes node_modules first)
pnpm install --force

# Update dependencies
pnpm update

# Add dependency to specific package
pnpm --filter teacher add lodash
pnpm --filter @edrolo/shared-hooks add @tanstack/react-query
```

## Development

```bash
cd frontend

# Start all dev servers
pnpm dev

# Start specific app
pnpm --filter teacher dev
pnpm --filter admin dev
pnpm --filter student dev
pnpm --filter staff dev

# Start with specific port
pnpm --filter teacher dev -- --port 3001
```

## Building

```bash
cd frontend

# Build all packages
pnpm build

# Build specific app
pnpm --filter teacher build

# Build with Turbo (uses caching)
pnpm turbo build

# Build only affected packages
pnpm turbo build --filter=...[origin/main]

# Clean build artifacts
pnpm clean
```

## Testing

```bash
# Run all tests
pnpm test

# Run tests for specific package
pnpm --filter teacher test
pnpm --filter @edrolo/shared-hooks test

# Watch mode
pnpm test -- --watch

# Coverage
pnpm test -- --coverage
```

## Linting & Formatting

```bash
# Lint all packages
pnpm lint

# Lint with auto-fix
pnpm lint:fix

# Format code
pnpm format

# Check formatting
pnpm format:check

# Type check
pnpm typecheck
```

## API Client Generation

```bash
# Regenerate API client from OpenAPI spec
pnpm --filter @edrolo/api-client generate

# Or if there's a root script
pnpm generate:api
```

## Turbo Commands

```bash
# Run task across all packages
pnpm turbo <task>

# Common Turbo tasks
pnpm turbo build        # Build all
pnpm turbo test         # Test all
pnpm turbo lint         # Lint all
pnpm turbo typecheck    # Type check all

# Filter by package
pnpm turbo build --filter=teacher
pnpm turbo test --filter=@edrolo/shared-*

# Filter by changes from main
pnpm turbo build --filter=...[origin/main]

# Dry run (show what would run)
pnpm turbo build --dry-run
```

## Package Filters

```bash
# By exact name
pnpm --filter teacher <command>

# By scope
pnpm --filter "@edrolo/*" <command>

# By pattern
pnpm --filter "*shared*" <command>

# Multiple filters
pnpm --filter teacher --filter admin <command>
```

## Workspaces

```bash
# List all workspaces
pnpm ls --depth 0

# Run command in all workspaces
pnpm -r <command>

# Run command in all workspaces in parallel
pnpm -r --parallel <command>
```

## Arguments

If `$ARGUMENTS` provided, run that pnpm command:

```bash
cd frontend && pnpm $ARGUMENTS
```
