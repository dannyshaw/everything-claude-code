---
name: edrolo-frontend-patterns
description: TypeScript/React frontend patterns for Edrolo including TanStack Router, TanStack Query, shadcn/ui, and testing with Vitest.
---

# Edrolo Frontend Development Patterns

Detailed frontend patterns and conventions for the Edrolo TypeScript/React applications.

---

## Project Structure

```
frontend/
├── apps/
│   ├── teacher/           # Teacher portal (main app)
│   │   ├── src/
│   │   │   ├── routes/    # TanStack Router file-based routes
│   │   │   ├── components/# App-specific components
│   │   │   ├── hooks/     # App-specific hooks
│   │   │   └── main.tsx   # Entry point
│   │   └── vite.config.ts
│   ├── admin/             # Admin portal
│   ├── student/           # Student portal
│   ├── staff/             # Staff portal
│   └── shared/            # Shared app utilities
├── libs/
│   ├── api-client/        # Generated OpenAPI client (@hey-api/openapi-ts)
│   ├── shared-hooks/      # Shared React hooks
│   ├── shared-components/ # Shared UI components
│   ├── shared-utils/      # Utility functions (cn, etc.)
│   └── test-utils/        # Testing utilities (renderWithMocks)
└── turbo.json             # Turbo monorepo config
```

---

## TanStack Router Patterns

### File-Based Routing

```
src/routes/
├── __root.tsx             # Root layout
├── index.tsx              # / route
├── schools/
│   ├── index.tsx          # /schools
│   ├── $schoolId.tsx      # /schools/:schoolId
│   └── $schoolId/
│       ├── classes.tsx    # /schools/:schoolId/classes
│       └── settings.tsx   # /schools/:schoolId/settings
└── _authenticated.tsx     # Layout for authenticated routes
```

### Route Definition

```typescript
// src/routes/schools/$schoolId.tsx
import { createFileRoute } from '@tanstack/react-router'
import { SchoolsService } from '@edrolo/api-client'

export const Route = createFileRoute('/schools/$schoolId')({
  // Load data before rendering
  loader: async ({ params }) => {
    const school = await SchoolsService.schoolsRetrieve({
      id: parseInt(params.schoolId),
    })
    return { school }
  },

  // Route-level error handling
  errorComponent: ({ error }) => (
    <div>Error loading school: {error.message}</div>
  ),

  component: SchoolPage,
})

function SchoolPage() {
  const { school } = Route.useLoaderData()

  return (
    <div>
      <h1>{school.name}</h1>
      {/* Page content */}
    </div>
  )
}
```

### Authentication Guard

```typescript
// src/routes/_authenticated.tsx
import { createFileRoute, redirect, Outlet } from '@tanstack/react-router'
import { useAuth } from '@edrolo/shared-hooks'

export const Route = createFileRoute('/_authenticated')({
  beforeLoad: async ({ context }) => {
    // Check auth before loading any child routes
    if (!context.auth.isAuthenticated) {
      throw redirect({
        to: '/login',
        search: { redirect: location.pathname },
      })
    }
  },

  component: AuthenticatedLayout,
})

function AuthenticatedLayout() {
  return (
    <div className="authenticated-layout">
      <Sidebar />
      <main>
        <Outlet />
      </main>
    </div>
  )
}
```

### Route Parameters

```typescript
// Accessing route params
import { useParams } from '@tanstack/react-router'

function ClassList() {
  const { schoolId } = useParams({ from: '/schools/$schoolId' })

  // Use schoolId for queries
  const { data: classes } = useSchoolClasses(parseInt(schoolId))

  return <div>{/* Render classes */}</div>
}
```

---

## TanStack Query Patterns

### Query Key Convention

Use snake-case resource names followed by identifiers:

```typescript
// Query key patterns
queryKey: ['schools']                              // List all schools
queryKey: ['schools', schoolId]                    // Single school
queryKey: ['school-classes', schoolId]             // School's classes
queryKey: ['class-students', classId]              // Class's students
queryKey: ['class-course-progress', classPk]       // Nested resource

// For filtering/pagination
queryKey: ['schools', { status: 'active', page: 1 }]
```

### Custom Query Hooks

```typescript
// libs/shared-hooks/src/useSchool.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { SchoolsService } from '@edrolo/api-client'

export function useSchool(schoolId: number) {
  return useQuery({
    queryKey: ['schools', schoolId],
    queryFn: () => SchoolsService.schoolsRetrieve({ id: schoolId }),
    enabled: !!schoolId,
  })
}

export function useSchools(filters?: SchoolFilters) {
  return useQuery({
    queryKey: ['schools', filters],
    queryFn: () => SchoolsService.schoolsList(filters),
  })
}

export function useUpdateSchool() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: ({ id, data }: { id: number; data: UpdateSchoolData }) =>
      SchoolsService.schoolsPartialUpdate({ id, requestBody: data }),

    onSuccess: (updatedSchool) => {
      // Update cache
      queryClient.setQueryData(['schools', updatedSchool.id], updatedSchool)
      // Invalidate list
      queryClient.invalidateQueries({ queryKey: ['schools'] })
    },
  })
}
```

### Query with Dependencies

```typescript
// Query that depends on another query
function useClassDetails(classId: number) {
  const { data: classData } = useQuery({
    queryKey: ['classes', classId],
    queryFn: () => ClassesService.classesRetrieve({ id: classId }),
  })

  // Only fetch students after class data is loaded
  const { data: students } = useQuery({
    queryKey: ['class-students', classId],
    queryFn: () => ClassesService.classesStudentsList({ classId }),
    enabled: !!classData, // Dependent query
  })

  return { classData, students }
}
```

### Optimistic Updates

```typescript
function useToggleStudentActive() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: ({ studentId, isActive }: { studentId: number; isActive: boolean }) =>
      StudentsService.studentsPartialUpdate({
        id: studentId,
        requestBody: { is_active: isActive },
      }),

    onMutate: async ({ studentId, isActive }) => {
      // Cancel outgoing refetches
      await queryClient.cancelQueries({ queryKey: ['students', studentId] })

      // Snapshot previous value
      const previousStudent = queryClient.getQueryData(['students', studentId])

      // Optimistically update
      queryClient.setQueryData(['students', studentId], (old: Student) => ({
        ...old,
        is_active: isActive,
      }))

      return { previousStudent }
    },

    onError: (err, variables, context) => {
      // Rollback on error
      if (context?.previousStudent) {
        queryClient.setQueryData(
          ['students', variables.studentId],
          context.previousStudent
        )
      }
    },

    onSettled: (data, error, { studentId }) => {
      // Always refetch after error or success
      queryClient.invalidateQueries({ queryKey: ['students', studentId] })
    },
  })
}
```

---

## API Client & OpenAPI Types (CRITICAL)

**All frontend API calls MUST use the generated OpenAPI client.** Never manually define API types or make raw fetch calls.

### How It Works

1. **Backend**: Django endpoints are tagged in OpenAPI schema (e.g., `frontend-public`)
2. **Generation**: `@hey-api/openapi-ts` generates TypeScript types and services
3. **Frontend**: Import and use generated services with full type safety

### Generated Client Structure

The API client is generated from OpenAPI spec using @hey-api/openapi-ts:

```typescript
// libs/api-client/src/services.ts (generated)
export class SchoolsService {
  static schoolsList(params?: SchoolsListParams): Promise<School[]>
  static schoolsCreate(data: CreateSchool): Promise<School>
  static schoolsRetrieve(params: { id: number }): Promise<School>
  static schoolsUpdate(params: { id: number; requestBody: School }): Promise<School>
  static schoolsPartialUpdate(params: { id: number; requestBody: Partial<School> }): Promise<School>
  static schoolsDestroy(params: { id: number }): Promise<void>
}
```

### Regenerating the API Client

When backend endpoints change, regenerate the client:

```bash
cd frontend

# Regenerate API client from OpenAPI schema
pnpm --filter @edrolo/api-client generate

# Or if there's a root script
pnpm generate:api
```

### Available Tags & Apps

| Tag | Frontend App | Description |
|-----|--------------|-------------|
| `frontend-public` | teacher (main app) | Public-facing teacher portal endpoints |
| `admin-api` | admin | Admin portal endpoints |
| `student-api` | student | Student portal endpoints |
| `staff-api` | staff | Staff/internal tool endpoints |

### Adding a New Endpoint to Frontend

1. **Backend**: Add the appropriate tag to your view (see Django patterns)
2. **Regenerate**: Run `pnpm generate:api` in frontend
3. **Import**: Use the generated service in your component

```typescript
// After regenerating, new endpoints are available
import { NewFeatureService } from '@edrolo/api-client'

const data = await NewFeatureService.newFeatureList()
```

### DO NOT

```typescript
// WRONG: Manual fetch calls
const response = await fetch('/api/schools/')
const schools = await response.json() as School[]  // No type safety!

// WRONG: Manually defined types
interface School {
  id: number
  name: string
}

// WRONG: Using any
const schools: any = await fetch('/api/schools/')
```

### DO

```typescript
// CORRECT: Use generated services
import { SchoolsService, type School } from '@edrolo/api-client'

const schools = await SchoolsService.schoolsList()  // Fully typed!
```

### CSRF Token Handling

```typescript
// libs/api-client/src/client.ts
import { OpenAPI } from './core/OpenAPI'

// Configure CSRF token injection
OpenAPI.TOKEN = async () => {
  const csrfToken = document.cookie
    .split('; ')
    .find(row => row.startsWith('csrftoken='))
    ?.split('=')[1]

  return csrfToken || ''
}

OpenAPI.HEADERS = {
  'X-CSRFToken': OpenAPI.TOKEN,
}
```

### Error Handling

```typescript
// Discriminated union error handling
import { ApiError } from '@edrolo/api-client'

async function createSchool(data: CreateSchool) {
  try {
    return await SchoolsService.schoolsCreate(data)
  } catch (error) {
    if (error instanceof ApiError) {
      switch (error.status) {
        case 400:
          // Validation error
          throw new ValidationError(error.body)
        case 401:
          // Unauthorized - redirect to login
          window.location.href = '/login'
          break
        case 403:
          throw new PermissionError('You do not have permission to create schools')
        case 404:
          throw new NotFoundError('School not found')
        default:
          throw new Error('An unexpected error occurred')
      }
    }
    throw error
  }
}
```

---

## Component Patterns

### shadcn/ui Component Usage

```typescript
import { Button } from '@edrolo/shared-components/ui/button'
import { Card, CardHeader, CardTitle, CardContent } from '@edrolo/shared-components/ui/card'
import { Input } from '@edrolo/shared-components/ui/input'
import { Label } from '@edrolo/shared-components/ui/label'

function SchoolForm({ onSubmit }: { onSubmit: (data: FormData) => void }) {
  return (
    <Card>
      <CardHeader>
        <CardTitle>Create School</CardTitle>
      </CardHeader>
      <CardContent>
        <form onSubmit={handleSubmit}>
          <div className="space-y-4">
            <div className="space-y-2">
              <Label htmlFor="name">School Name</Label>
              <Input id="name" name="name" required />
            </div>
            <Button type="submit">Create School</Button>
          </div>
        </form>
      </CardContent>
    </Card>
  )
}
```

### CVA Variants

```typescript
import { cva, type VariantProps } from 'class-variance-authority'
import { cn } from '@edrolo/shared-utils'

const statusBadgeVariants = cva(
  'inline-flex items-center rounded-full px-2.5 py-0.5 text-xs font-medium',
  {
    variants: {
      status: {
        active: 'bg-green-100 text-green-800',
        inactive: 'bg-gray-100 text-gray-800',
        pending: 'bg-yellow-100 text-yellow-800',
        archived: 'bg-red-100 text-red-800',
      },
    },
    defaultVariants: {
      status: 'active',
    },
  }
)

interface StatusBadgeProps
  extends React.HTMLAttributes<HTMLSpanElement>,
    VariantProps<typeof statusBadgeVariants> {
  label?: string
}

export function StatusBadge({
  className,
  status,
  label,
  ...props
}: StatusBadgeProps) {
  return (
    <span className={cn(statusBadgeVariants({ status, className }))} {...props}>
      {label || status}
    </span>
  )
}
```

### cn Utility

```typescript
// libs/shared-utils/src/cn.ts
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}

// Usage
<div className={cn(
  'base-class',
  isActive && 'active-class',
  variant === 'large' && 'text-lg',
  className
)} />
```

### Component with Co-located Test

```typescript
// src/components/SchoolCard/SchoolCard.tsx
import { Card, CardHeader, CardTitle, CardContent } from '@edrolo/shared-components/ui/card'
import { StatusBadge } from '@edrolo/shared-components/ui/status-badge'
import type { School } from '@edrolo/api-client'

interface SchoolCardProps {
  school: School
  onClick?: () => void
}

export function SchoolCard({ school, onClick }: SchoolCardProps) {
  return (
    <Card
      className="cursor-pointer hover:shadow-md transition-shadow"
      onClick={onClick}
    >
      <CardHeader>
        <div className="flex items-center justify-between">
          <CardTitle>{school.name}</CardTitle>
          <StatusBadge status={school.is_active ? 'active' : 'inactive'} />
        </div>
      </CardHeader>
      <CardContent>
        <p className="text-sm text-muted-foreground">
          {school.student_count} students
        </p>
      </CardContent>
    </Card>
  )
}


// src/components/SchoolCard/SchoolCard.test.tsx (co-located)
import { render, screen, fireEvent } from '@testing-library/react'
import { SchoolCard } from './SchoolCard'

const mockSchool = {
  id: 1,
  name: 'Test School',
  is_active: true,
  student_count: 150,
}

describe('SchoolCard', () => {
  it('renders school name', () => {
    render(<SchoolCard school={mockSchool} />)

    expect(screen.getByText('Test School')).toBeInTheDocument()
  })

  it('shows student count', () => {
    render(<SchoolCard school={mockSchool} />)

    expect(screen.getByText('150 students')).toBeInTheDocument()
  })

  it('shows active status badge', () => {
    render(<SchoolCard school={mockSchool} />)

    expect(screen.getByText('active')).toBeInTheDocument()
  })

  it('calls onClick when clicked', () => {
    const handleClick = vi.fn()
    render(<SchoolCard school={mockSchool} onClick={handleClick} />)

    fireEvent.click(screen.getByText('Test School'))

    expect(handleClick).toHaveBeenCalledTimes(1)
  })
})
```

---

## Testing Patterns

### renderWithMocks Utility

```typescript
// libs/test-utils/src/renderWithMocks.tsx
import { render, type RenderOptions } from '@testing-library/react'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { RouterProvider, createMemoryRouter } from '@tanstack/react-router'
import { setupServer } from 'msw/node'
import { type RequestHandler } from 'msw'

interface RenderWithMocksOptions extends RenderOptions {
  handlers?: RequestHandler[]
  initialRoute?: string
  queryClient?: QueryClient
}

export function renderWithMocks(
  ui: React.ReactElement,
  options: RenderWithMocksOptions = {}
) {
  const {
    handlers = [],
    initialRoute = '/',
    queryClient = new QueryClient({
      defaultOptions: {
        queries: { retry: false },
        mutations: { retry: false },
      },
    }),
    ...renderOptions
  } = options

  // Setup MSW handlers
  const server = setupServer(...handlers)
  server.listen()

  function Wrapper({ children }: { children: React.ReactNode }) {
    return (
      <QueryClientProvider client={queryClient}>
        {children}
      </QueryClientProvider>
    )
  }

  const result = render(ui, { wrapper: Wrapper, ...renderOptions })

  return {
    ...result,
    server,
    queryClient,
  }
}
```

### Testing with MSW

```typescript
import { rest } from 'msw'
import { renderWithMocks } from '@edrolo/test-utils'
import { SchoolList } from './SchoolList'

const mockSchools = [
  { id: 1, name: 'School A', is_active: true, student_count: 100 },
  { id: 2, name: 'School B', is_active: false, student_count: 50 },
]

describe('SchoolList', () => {
  it('displays schools from API', async () => {
    renderWithMocks(<SchoolList />, {
      handlers: [
        rest.get('/api/schools/', (req, res, ctx) => {
          return res(ctx.json(mockSchools))
        }),
      ],
    })

    // Wait for data to load
    await waitFor(() => {
      expect(screen.getByText('School A')).toBeInTheDocument()
      expect(screen.getByText('School B')).toBeInTheDocument()
    })
  })

  it('shows loading state', () => {
    renderWithMocks(<SchoolList />, {
      handlers: [
        rest.get('/api/schools/', (req, res, ctx) => {
          return res(ctx.delay(100), ctx.json([]))
        }),
      ],
    })

    expect(screen.getByText('Loading...')).toBeInTheDocument()
  })

  it('shows error state on API failure', async () => {
    renderWithMocks(<SchoolList />, {
      handlers: [
        rest.get('/api/schools/', (req, res, ctx) => {
          return res(ctx.status(500), ctx.json({ error: 'Server error' }))
        }),
      ],
    })

    await waitFor(() => {
      expect(screen.getByText(/error/i)).toBeInTheDocument()
    })
  })
})
```

### Testing Hooks

```typescript
import { renderHook, waitFor } from '@testing-library/react'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { useSchool } from './useSchool'

function createWrapper() {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  })

  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  )
}

describe('useSchool', () => {
  it('fetches school data', async () => {
    const { result } = renderHook(() => useSchool(1), {
      wrapper: createWrapper(),
    })

    await waitFor(() => {
      expect(result.current.isSuccess).toBe(true)
    })

    expect(result.current.data?.name).toBe('Test School')
  })
})
```

---

## Form Patterns

### React Hook Form with Zod

```typescript
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const schoolSchema = z.object({
  name: z.string().min(1, 'Name is required').max(255),
  is_active: z.boolean().default(true),
  settings: z.object({
    timezone: z.string(),
    locale: z.string(),
  }).optional(),
})

type SchoolFormData = z.infer<typeof schoolSchema>

function CreateSchoolForm({ onSubmit }: { onSubmit: (data: SchoolFormData) => void }) {
  const form = useForm<SchoolFormData>({
    resolver: zodResolver(schoolSchema),
    defaultValues: {
      name: '',
      is_active: true,
    },
  })

  return (
    <form onSubmit={form.handleSubmit(onSubmit)}>
      <div className="space-y-4">
        <div>
          <Label htmlFor="name">Name</Label>
          <Input {...form.register('name')} />
          {form.formState.errors.name && (
            <p className="text-sm text-destructive">
              {form.formState.errors.name.message}
            </p>
          )}
        </div>

        <div className="flex items-center gap-2">
          <Switch
            checked={form.watch('is_active')}
            onCheckedChange={(checked) => form.setValue('is_active', checked)}
          />
          <Label>Active</Label>
        </div>

        <Button type="submit" disabled={form.formState.isSubmitting}>
          {form.formState.isSubmitting ? 'Creating...' : 'Create School'}
        </Button>
      </div>
    </form>
  )
}
```

---

## Common Patterns Reference

| Pattern | Location | Usage |
|---------|----------|-------|
| Query keys | `['resource-name', id]` | TanStack Query cache keys |
| Route loaders | `loader` in route files | Data loading before render |
| beforeLoad | `_authenticated.tsx` | Auth guards |
| cn utility | `@edrolo/shared-utils` | Tailwind class merging |
| CVA | Component variants | Type-safe variant styling |
| renderWithMocks | `@edrolo/test-utils` | Test rendering with MSW |
| Co-located tests | `Component.test.tsx` | Tests next to components |
| API client | `@edrolo/api-client` | Generated OpenAPI types/services |
| Generate API | `pnpm generate:api` | Regenerate after backend changes |
