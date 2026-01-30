---
name: edrolo-project-guidelines
description: Edrolo-specific development patterns, standards, and conventions for Django backend and TypeScript/React frontend development.
---

# Edrolo Project Guidelines

Project-specific patterns and conventions for the Edrolo education platform.

---

## Architecture Overview

**Tech Stack:**
- **Backend**: Django 4.x, Django REST Framework, Celery, PostgreSQL
- **Frontend**: TypeScript, React, TanStack Router, TanStack Query, shadcn/ui
- **Build**: Turbo monorepo (frontend), Docker (backend)
- **Testing**: pytest + Django TestCase (backend), Vitest + MSW (frontend)

**Project Structure:**
```
tod_project/
├── tod_django/              # Django backend
│   ├── common/              # Shared utilities and base classes
│   ├── tod_api/             # REST API
│   ├── auth_service/        # Authentication
│   ├── schools/             # School management
│   ├── classes/             # Class management
│   └── ...
├── frontend/                # TypeScript monorepo
│   ├── apps/
│   │   ├── teacher/         # Teacher portal
│   │   ├── admin/           # Admin portal
│   │   ├── student/         # Student portal
│   │   ├── staff/           # Staff portal
│   │   └── shared/          # Shared app utilities
│   └── libs/
│       ├── api-client/      # Generated OpenAPI client
│       ├── shared-hooks/    # Shared React hooks
│       ├── shared-components/# Shared UI components
│       └── ...
└── docker/                  # Docker configuration
```

---

## Standardization Decisions

These patterns were established through team consensus:

| Area | Standard | Notes |
|------|----------|-------|
| **Timestamps** | `TimeStampedModel` base class | Use `created_at`/`updated_at` |
| **Soft Delete** | Hard delete by default | Soft delete only when explicitly required |
| **Test Framework** | Both pytest and Django TestCase | Developer preference |
| **API Response** | No envelope | Return data directly, HTTP status for errors |
| **Permissions** | Mixed naming | `Is*` for roles, `Has*` for permissions, `Can*` for actions |
| **View Types** | ViewSet for CRUD, APIView for custom | |
| **Query Keys** | Snake-case + IDs | `['resource-name', id]` |
| **Test Location** | Co-located | `Component.test.tsx` next to `Component.tsx` |

---

## Django Patterns

### Base Models

All models should inherit from appropriate base classes:

```python
# Use TimeStampedModel for automatic timestamps
from tod_django.common.models import TimeStampedModel

class MyModel(TimeStampedModel):
    """Inherits created_at and updated_at fields."""
    name = models.CharField(max_length=255)

    class Meta:
        ordering = ['-created_at']
```

### Available Base Classes

| Base Class | Purpose | Fields Added |
|------------|---------|--------------|
| `TimeStampedModel` | Automatic timestamps | `created_at`, `updated_at` |
| `OrderableModel` | Sortable items | `order` field |
| `BaseModelWithMetadata` | Models with JSONB metadata | `metadata` field |

### View Selection

```python
# Use ViewSet for standard CRUD operations
class SchoolViewSet(viewsets.ModelViewSet):
    queryset = School.objects.all()
    serializer_class = SchoolSerializer
    permission_classes = [IsAuthenticated, HasSchoolPermission]

# Use APIView for custom endpoints
class SchoolStatsAPIView(APIView):
    permission_classes = [IsAuthenticated]

    def get(self, request, school_pk):
        # Custom logic here
        return Response(stats_data)
```

### Permission Naming Convention

```python
# Is* for role checks
class IsTeacher(BasePermission):
    """Check if user has teacher role."""

# Has* for permission checks
class HasSchoolPermission(BasePermission):
    """Check if user has permission for this school."""

# Can* for action checks
class CanEditCurriculum(BasePermission):
    """Check if user can edit curriculum."""
```

### Stache Pattern (Denormalization)

Use the Stache pattern for denormalized counts and aggregations:

```python
class School(TimeStampedModel):
    name = models.CharField(max_length=255)

    # Stache fields for denormalized data
    stache_student_count = models.IntegerField(default=0)
    stache_class_count = models.IntegerField(default=0)

    def refresh_stache(self):
        """Refresh denormalized counts."""
        self.stache_student_count = self.students.count()
        self.stache_class_count = self.classes.count()
        self.save(update_fields=['stache_student_count', 'stache_class_count'])
```

### Settings Pattern (Classy Settings)

```python
# Use Classy Settings for environment configuration
from configurations import Configuration

class BaseSettings(Configuration):
    DEBUG = False

class DevSettings(BaseSettings):
    DEBUG = True

class TestSettings(BaseSettings):
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.sqlite3',
        }
    }
```

### Running Tests

```bash
# Always use TestSettings
DJANGO_SETTINGS_CLASS=TestSettings pytest <path/to/tests>

# Run specific test file
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/schools/tests/test_views.py -v

# Run with coverage
DJANGO_SETTINGS_CLASS=TestSettings pytest --cov=tod_django
```

---

## Frontend Patterns

### TanStack Query Keys

Use snake-case resource names followed by IDs:

```typescript
// Correct query key patterns
const { data } = useQuery({
  queryKey: ['school-faculties', schoolId],
  queryFn: () => fetchSchoolFaculties(schoolId),
})

const { data } = useQuery({
  queryKey: ['class-course-progress', classPk],
  queryFn: () => fetchClassProgress(classPk),
})

// For nested resources
queryKey: ['schools', schoolId, 'classes', classId, 'students']
```

### API Client Usage

The API client is generated from OpenAPI spec using @hey-api/openapi-ts:

```typescript
import { SchoolsService } from '@edrolo/api-client'

// Use generated service methods
const schools = await SchoolsService.schoolsList()
const school = await SchoolsService.schoolsRetrieve({ id: schoolId })
```

### Component Structure

```typescript
// Component with co-located test
// src/components/SchoolCard/SchoolCard.tsx
interface SchoolCardProps {
  school: School
  onSelect?: (school: School) => void
}

export function SchoolCard({ school, onSelect }: SchoolCardProps) {
  return (
    <Card onClick={() => onSelect?.(school)}>
      <CardHeader>
        <CardTitle>{school.name}</CardTitle>
      </CardHeader>
      <CardContent>
        <p>{school.student_count} students</p>
      </CardContent>
    </Card>
  )
}

// src/components/SchoolCard/SchoolCard.test.tsx (co-located)
import { render, screen } from '@testing-library/react'
import { SchoolCard } from './SchoolCard'

describe('SchoolCard', () => {
  it('renders school name', () => {
    render(<SchoolCard school={mockSchool} />)
    expect(screen.getByText(mockSchool.name)).toBeInTheDocument()
  })
})
```

### Test Utilities

Use the shared `renderWithMocks` utility:

```typescript
import { renderWithMocks } from '@edrolo/test-utils'

describe('SchoolList', () => {
  it('displays schools from API', async () => {
    renderWithMocks(<SchoolList />, {
      handlers: [
        rest.get('/api/schools/', (req, res, ctx) => {
          return res(ctx.json(mockSchools))
        }),
      ],
    })

    await waitFor(() => {
      expect(screen.getByText('School A')).toBeInTheDocument()
    })
  })
})
```

### Styling with CVA

Use class-variance-authority for component variants:

```typescript
import { cva, type VariantProps } from 'class-variance-authority'
import { cn } from '@edrolo/shared-utils'

const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-md font-medium',
  {
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground',
        secondary: 'bg-secondary text-secondary-foreground',
        destructive: 'bg-destructive text-destructive-foreground',
      },
      size: {
        default: 'h-10 px-4 py-2',
        sm: 'h-9 px-3',
        lg: 'h-11 px-8',
      },
    },
    defaultVariants: {
      variant: 'default',
      size: 'default',
    },
  }
)

interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {}

export function Button({ className, variant, size, ...props }: ButtonProps) {
  return (
    <button className={cn(buttonVariants({ variant, size, className }))} {...props} />
  )
}
```

---

## Celery Task Patterns

```python
from celery import shared_task
from tod_django.common.celery import app

@shared_task(bind=True, max_retries=3)
def process_school_data(self, school_id: int):
    """Process school data with retry logic."""
    try:
        school = School.objects.get(pk=school_id)
        # Processing logic
    except School.DoesNotExist:
        # Don't retry for missing data
        return
    except Exception as exc:
        # Retry with exponential backoff
        raise self.retry(exc=exc, countdown=2 ** self.request.retries)
```

### Redis Configuration

- **Broker**: Redis DB 4
- **Result Backend**: Redis DB 5

---

## Authentication

The system uses multiple authentication backends:

1. **ExpirationBackend**: Token expiration handling
2. **RulesBackend**: Rule-based permissions
3. **ModelBackend**: Standard Django auth
4. **GoogleOAuth2**: Google SSO
5. **SAMLAuth**: SAML-based SSO

```python
# Check authentication in views
class MyView(APIView):
    permission_classes = [IsAuthenticated]

    def get(self, request):
        user = request.user
        # User is authenticated via any of the backends
```

---

## Code Quality Standards

### DO

- Use `TimeStampedModel` for models needing timestamps
- Use ViewSet for CRUD, APIView for custom endpoints
- Co-locate test files with components
- Use snake-case query keys: `['resource-name', id]`
- Follow permission naming: `Is*` (roles), `Has*` (permissions), `Can*` (actions)
- Run tests with `DJANGO_SETTINGS_CLASS=TestSettings`

### DON'T

- Don't use soft delete unless explicitly required
- Don't create `_ts` timestamp fields (use `_at`)
- Don't use centralized `__tests__` folders
- Don't wrap API responses in envelopes
- Don't use `SafeDeleteModel` by default

---

## Quick Commands Reference

| Command | Purpose |
|---------|---------|
| `/test-backend` | Run Django tests with TestSettings |
| `/test-frontend` | Run Vitest tests in frontend monorepo |
| `/format` | Format code (Prettier + Ruff) |
| `/pre-commit` | Run pre-commit hooks |
| `/pnpm` | Common pnpm commands reference |
| `/build` | Build applications |
| `/dev` | Start development servers |

### Essential Commands

```bash
# Backend tests (ALWAYS use TestSettings)
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/

# Frontend tests
cd frontend && pnpm test

# Format all code
ruff format tod_django/ && cd frontend && pnpm format

# Pre-commit
pre-commit run --all-files

# Start development
python manage.py runserver  # Backend
cd frontend && pnpm dev     # Frontend
```

---

## Related Skills

- `edrolo-django-patterns.md` - Detailed Django patterns
- `edrolo-frontend-patterns.md` - Detailed frontend patterns
- `coding-standards.md` - General coding best practices

## LSP Configuration

The plugin includes LSP server configurations (`.lsp.json` at plugin root) for:
- **Python**: Pyright for type checking and code intelligence
- **TypeScript**: typescript-language-server for TS/TSX/JS/JSX files

Install language servers:
```bash
# Python
pip install pyright
# or
npm install -g pyright

# TypeScript
npm install -g typescript-language-server typescript
```
