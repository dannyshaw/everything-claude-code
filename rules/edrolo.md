# Edrolo-Specific Rules

These rules override or extend the base rules for Edrolo development.

## API Response Format (OVERRIDES rules/patterns.md)

**No response envelopes** - Return data directly, use HTTP status codes for errors:

```python
# CORRECT: Direct response
class SchoolViewSet(viewsets.ModelViewSet):
    def list(self, request):
        schools = self.get_queryset()
        serializer = self.get_serializer(schools, many=True)
        return Response(serializer.data)  # Direct array, no wrapper

# WRONG: Envelope pattern
return Response({
    'success': True,
    'data': serializer.data,  # Don't wrap in envelope
    'meta': {...}
})
```

## Testing Requirements (EXTENDS rules/testing.md)

### Django Tests - ALWAYS Use TestSettings

```bash
# MANDATORY: Include DJANGO_SETTINGS_CLASS
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/

# WRONG: Will use wrong database/settings
pytest tod_django/  # BLOCKED by hook
```

### Frontend Tests - Use Vitest

```bash
# Frontend tests use Vitest, not Playwright
cd frontend && pnpm test

# Run specific test
cd frontend && pnpm test SchoolCard
```

### Test File Location - Co-located

```
# CORRECT: Co-located tests
src/components/SchoolCard/
├── SchoolCard.tsx
└── SchoolCard.test.tsx

# WRONG: Centralized test folders
src/components/SchoolCard/SchoolCard.tsx
src/__tests__/SchoolCard.test.tsx
```

## URL Security Testing (CRITICAL)

**Every new endpoint must pass URL security validation:**

```bash
# 1. Run security test
DJANGO_SETTINGS_CLASS=TestSettings pytest test_site.py -v

# 2. If new URLs, export and review
DJANGO_SETTINGS_CLASS=TestSettings ./manage.py export_url_security_file

# 3. Review url_security_spec.csv
#    - Find NEW? entries
#    - Verify permissions are correct
#    - Change status to OK

# 4. Re-run test_site.py
```

**Never skip this workflow when adding/modifying URL patterns.**

## OpenAPI Schema Tagging (REQUIRED for Frontend)

All API endpoints consumed by frontend MUST have OpenAPI tags:

```python
from drf_spectacular.utils import extend_schema

# Tag endpoints for frontend type generation
@extend_schema(tags=['frontend-public'])
class SchoolViewSet(viewsets.ModelViewSet):
    queryset = School.objects.all()
    serializer_class = SchoolSerializer

# Available tags:
# - frontend-public: Public frontend consumption
# - admin-api: Admin portal endpoints
# - student-api: Student portal endpoints
# - staff-api: Staff portal endpoints
```

After backend changes, regenerate frontend types:
```bash
cd frontend && pnpm generate:api
```

## Serializer Field Definitions

**Always use explicit field lists:**

```python
# CORRECT: Explicit fields
class SchoolSerializer(serializers.ModelSerializer):
    class Meta:
        model = School
        fields = ['id', 'name', 'student_count', 'created_at']

# WRONG: Implicit all fields (causes TypeScript issues)
class SchoolSerializer(serializers.ModelSerializer):
    class Meta:
        model = School
        fields = '__all__'  # Don't do this
```

## Django Model Patterns

### Use TimeStampedModel

```python
from tod_django.common.models import TimeStampedModel

class MyModel(TimeStampedModel):
    """Automatically gets created_at and updated_at fields."""
    name = models.CharField(max_length=255)
```

### Stache Pattern for Denormalization

Prefix denormalized/cached fields with `stache_`:

```python
class School(TimeStampedModel):
    name = models.CharField(max_length=255)

    # Denormalized counts
    stache_student_count = models.IntegerField(default=0)
    stache_class_count = models.IntegerField(default=0)

    def refresh_stache(self):
        self.stache_student_count = self.students.count()
        self.stache_class_count = self.classes.count()
        self.save(update_fields=['stache_student_count', 'stache_class_count'])
```

### No Soft Delete by Default

Use hard delete unless explicitly required:

```python
# CORRECT: Hard delete (default)
school.delete()

# ONLY when explicitly required: Soft delete
class ArchivedModel(TimeStampedModel):
    is_archived = models.BooleanField(default=False)
    archived_at = models.DateTimeField(null=True, blank=True)
```

## View Selection

```python
# ViewSet: Standard CRUD operations
class SchoolViewSet(viewsets.ModelViewSet):
    queryset = School.objects.all()
    serializer_class = SchoolSerializer

# APIView: Custom/non-CRUD endpoints
class SchoolStatsAPIView(APIView):
    def get(self, request, school_pk):
        # Custom aggregation logic
        return Response(stats)
```

## Permission Naming Convention

```python
# Is* - Role checks
class IsTeacher(BasePermission):
    """User has teacher role."""

# Has* - Permission checks
class HasSchoolAccess(BasePermission):
    """User has access to this school."""

# Can* - Action checks
class CanEditCurriculum(BasePermission):
    """User can edit curriculum content."""
```

## Frontend Patterns

### Query Keys - Snake Case

```typescript
// CORRECT: Snake-case with IDs
queryKey: ['school-faculties', schoolId]
queryKey: ['class-students', classId]

// WRONG: camelCase or inconsistent
queryKey: ['schoolFaculties', schoolId]
```

### Use Generated API Client

```typescript
import { SchoolsService } from '@edrolo/api-client'

// CORRECT: Use generated service
const schools = await SchoolsService.schoolsList()

// WRONG: Raw fetch
const schools = await fetch('/api/schools/')  // Don't do this
```

## Code Review Agents

Use Edrolo-specific reviewers:

| Agent | When to Use |
|-------|-------------|
| `edrolo-code-reviewer` | General code review |
| `edrolo-django-reviewer` | Django-specific review |
| `security-reviewer` | Security-sensitive code |

## Coding Style (EXTENDS rules/coding-style.md)

### Python Mutation is Acceptable

Unlike JavaScript, Django models are idiomatically mutated:

```python
# ACCEPTABLE in Django
def update_school(school, name):
    school.name = name
    school.save()
    return school

# Also acceptable: QuerySet updates
School.objects.filter(pk=school_id).update(name=name)
```

### Debug Statement Cleanup

Remove before commit (enforced by Stop hook):

```python
# Remove these
print(f"Debug: {value}")
import pdb; pdb.set_trace()

# TypeScript - remove these
console.log('debug', value)
```

## Security Scanning

Run before commits touching sensitive areas:

```bash
# Quick Python scan
bandit --recursive --exit-zero tod_django/

# Full scan
semgrep scan --config=auto .

# Secrets detection
trufflehog filesystem . --no-update --results=verified
```

Use `/security-scan` command for guidance.
