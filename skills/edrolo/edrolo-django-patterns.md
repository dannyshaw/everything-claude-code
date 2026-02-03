---
name: edrolo-django-patterns
description: Django-specific patterns for Edrolo backend development including DRF, Celery, authentication, and database patterns.
---

# Edrolo Django Development Patterns

Detailed Django patterns and conventions for the Edrolo backend.

---

## Model Patterns

### Base Model Hierarchy

```python
# tod_django/common/models.py

class TimeStampedModel(models.Model):
    """Base model with automatic timestamps."""
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        abstract = True


class OrderableModel(models.Model):
    """Base model for sortable items."""
    order = models.PositiveIntegerField(default=0, db_index=True)

    class Meta:
        abstract = True
        ordering = ['order']


class BaseModelWithMetadata(TimeStampedModel):
    """Base model with JSONB metadata field."""
    metadata = models.JSONField(default=dict, blank=True)

    class Meta:
        abstract = True
```

### Creating New Models

```python
from tod_django.common.models import TimeStampedModel

class Course(TimeStampedModel):
    """
    Course model example.

    Inherits: created_at, updated_at
    """
    name = models.CharField(max_length=255)
    description = models.TextField(blank=True)
    school = models.ForeignKey(
        'schools.School',
        on_delete=models.CASCADE,
        related_name='courses'
    )
    is_active = models.BooleanField(default=True)

    # Stache fields for denormalization
    stache_enrollment_count = models.IntegerField(default=0)

    class Meta:
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['school', 'is_active']),
        ]

    def __str__(self):
        return self.name

    def refresh_stache(self):
        """Refresh denormalized enrollment count."""
        self.stache_enrollment_count = self.enrollments.count()
        self.save(update_fields=['stache_enrollment_count', 'updated_at'])
```

### Stache Pattern Details

The Stache pattern is used for denormalized counts and computed values:

```python
# When to use Stache:
# - Frequently accessed counts
# - Expensive aggregations
# - Read-heavy data

class School(TimeStampedModel):
    name = models.CharField(max_length=255)

    # Stache fields (prefix with stache_)
    stache_student_count = models.IntegerField(default=0)
    stache_teacher_count = models.IntegerField(default=0)
    stache_class_count = models.IntegerField(default=0)

    def refresh_stache(self):
        """Call after related data changes."""
        self.stache_student_count = self.students.count()
        self.stache_teacher_count = self.teachers.count()
        self.stache_class_count = self.classes.count()
        self.save(update_fields=[
            'stache_student_count',
            'stache_teacher_count',
            'stache_class_count',
            'updated_at'
        ])


# Trigger stache refresh via signals or Celery tasks
@receiver(post_save, sender=Student)
def update_school_stache(sender, instance, **kwargs):
    from tod_django.schools.tasks import refresh_school_stache
    refresh_school_stache.delay(instance.school_id)
```

---

## Django REST Framework Patterns

### ViewSet for CRUD Operations

```python
from rest_framework import viewsets, status
from rest_framework.decorators import action
from rest_framework.response import Response

class SchoolViewSet(viewsets.ModelViewSet):
    """
    ViewSet for School CRUD operations.

    Endpoints:
    - GET /schools/ - list
    - POST /schools/ - create
    - GET /schools/{id}/ - retrieve
    - PUT /schools/{id}/ - update
    - PATCH /schools/{id}/ - partial_update
    - DELETE /schools/{id}/ - destroy
    """
    queryset = School.objects.all()
    serializer_class = SchoolSerializer
    permission_classes = [IsAuthenticated, HasSchoolPermission]
    filterset_class = SchoolFilterSet

    def get_queryset(self):
        """Filter queryset based on user permissions."""
        user = self.request.user
        if user.is_staff:
            return School.objects.all()
        return School.objects.filter(members__user=user)

    @action(detail=True, methods=['post'])
    def archive(self, request, pk=None):
        """Custom action: POST /schools/{id}/archive/"""
        school = self.get_object()
        school.is_archived = True
        school.save(update_fields=['is_archived', 'updated_at'])
        return Response({'status': 'archived'})
```

### APIView for Custom Endpoints

```python
from rest_framework.views import APIView

class SchoolDashboardAPIView(APIView):
    """
    Custom endpoint for school dashboard data.

    GET /schools/{school_pk}/dashboard/
    """
    permission_classes = [IsAuthenticated, HasSchoolPermission]

    def get(self, request, school_pk):
        school = get_object_or_404(School, pk=school_pk)
        self.check_object_permissions(request, school)

        # Custom aggregation logic
        data = {
            'total_students': school.stache_student_count,
            'active_classes': school.classes.filter(is_active=True).count(),
            'recent_activity': self._get_recent_activity(school),
        }
        return Response(data)

    def _get_recent_activity(self, school):
        # Complex query logic
        pass
```

### Serializer Patterns

```python
from rest_framework import serializers

class SchoolSerializer(serializers.ModelSerializer):
    """Standard model serializer."""

    # Computed fields
    student_count = serializers.IntegerField(
        source='stache_student_count',
        read_only=True
    )

    class Meta:
        model = School
        fields = [
            'id', 'name', 'created_at', 'updated_at',
            'student_count', 'is_active'
        ]
        read_only_fields = ['created_at', 'updated_at']


class SchoolCreateSerializer(serializers.ModelSerializer):
    """Serializer for school creation with validation."""

    class Meta:
        model = School
        fields = ['name', 'settings']

    def validate_name(self, value):
        if School.objects.filter(name__iexact=value).exists():
            raise serializers.ValidationError('School name already exists')
        return value

    def create(self, validated_data):
        validated_data['created_by'] = self.context['request'].user
        return super().create(validated_data)
```

---

## Permission Patterns

### Permission Class Naming

Follow the established convention:

```python
from rest_framework.permissions import BasePermission

# Is* - Role checks
class IsTeacher(BasePermission):
    """Check if user has teacher role."""
    message = 'User must be a teacher.'

    def has_permission(self, request, view):
        return hasattr(request.user, 'teacher_profile')


class IsSchoolAdmin(BasePermission):
    """Check if user is a school administrator."""

    def has_permission(self, request, view):
        return request.user.groups.filter(name='school_admin').exists()


# Has* - Permission checks
class HasSchoolPermission(BasePermission):
    """Check if user has permission for the requested school."""

    def has_object_permission(self, request, view, obj):
        school = obj if isinstance(obj, School) else getattr(obj, 'school', None)
        if not school:
            return True
        return request.user.has_school_permission(school)


class HasCurriculumAccess(BasePermission):
    """Check if user has curriculum access."""

    def has_permission(self, request, view):
        return request.user.has_perm('curriculum.view_curriculum')


# Can* - Action checks
class CanEditCurriculum(BasePermission):
    """Check if user can edit curriculum."""

    def has_object_permission(self, request, view, obj):
        if request.method in ['GET', 'HEAD', 'OPTIONS']:
            return True
        return request.user.can_edit_curriculum(obj)


class CanManageStudents(BasePermission):
    """Check if user can manage students in a class."""

    def has_object_permission(self, request, view, obj):
        return obj.teachers.filter(user=request.user).exists()
```

### Using Permissions in Views

```python
class ClassViewSet(viewsets.ModelViewSet):
    permission_classes = [
        IsAuthenticated,
        IsTeacher | IsSchoolAdmin,  # OR condition
        HasSchoolPermission,
    ]

    def get_permissions(self):
        """Dynamic permissions based on action."""
        if self.action in ['create', 'update', 'destroy']:
            return [IsAuthenticated(), CanManageStudents()]
        return super().get_permissions()
```

---

## Testing Patterns

### Test Setup

```bash
# Always run with TestSettings
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_django/path/to/tests.py -v
```

### pytest Style (Preferred for new tests)

```python
import pytest
from rest_framework.test import APIClient
from tod_django.schools.factories import SchoolFactory, UserFactory

@pytest.fixture
def api_client():
    return APIClient()

@pytest.fixture
def authenticated_client(api_client):
    user = UserFactory()
    api_client.force_authenticate(user=user)
    api_client.user = user
    return api_client

@pytest.fixture
def school():
    return SchoolFactory()


class TestSchoolAPI:
    @pytest.mark.django_db
    def test_list_schools(self, authenticated_client, school):
        """Test listing schools returns expected data."""
        response = authenticated_client.get('/api/schools/')

        assert response.status_code == 200
        assert len(response.data) >= 1
        assert response.data[0]['name'] == school.name

    @pytest.mark.django_db
    def test_create_school_requires_auth(self, api_client):
        """Test school creation requires authentication."""
        response = api_client.post('/api/schools/', {'name': 'New School'})

        assert response.status_code == 401

    @pytest.mark.django_db
    def test_school_student_count(self, school):
        """Test stache student count is accurate."""
        StudentFactory.create_batch(5, school=school)
        school.refresh_stache()

        assert school.stache_student_count == 5
```

### Django TestCase Style (Also acceptable)

```python
from django.test import TestCase
from rest_framework.test import APITestCase

class SchoolAPITestCase(APITestCase):
    """Test case for School API endpoints."""

    def setUp(self):
        self.user = UserFactory()
        self.client.force_authenticate(user=self.user)
        self.school = SchoolFactory()

    def test_retrieve_school(self):
        """Test retrieving a single school."""
        response = self.client.get(f'/api/schools/{self.school.pk}/')

        self.assertEqual(response.status_code, 200)
        self.assertEqual(response.data['name'], self.school.name)

    def test_update_school(self):
        """Test updating school name."""
        response = self.client.patch(
            f'/api/schools/{self.school.pk}/',
            {'name': 'Updated Name'}
        )

        self.assertEqual(response.status_code, 200)
        self.school.refresh_from_db()
        self.assertEqual(self.school.name, 'Updated Name')
```

### Factory Patterns

```python
import factory
from factory.django import DjangoModelFactory

class UserFactory(DjangoModelFactory):
    class Meta:
        model = 'auth.User'

    username = factory.Sequence(lambda n: f'user{n}')
    email = factory.LazyAttribute(lambda obj: f'{obj.username}@example.com')
    first_name = factory.Faker('first_name')
    last_name = factory.Faker('last_name')


class SchoolFactory(DjangoModelFactory):
    class Meta:
        model = 'schools.School'

    name = factory.Sequence(lambda n: f'School {n}')
    is_active = True


class StudentFactory(DjangoModelFactory):
    class Meta:
        model = 'students.Student'

    user = factory.SubFactory(UserFactory)
    school = factory.SubFactory(SchoolFactory)
    grade = factory.Faker('random_int', min=7, max=12)
```

### URL Security Testing (CRITICAL)

When adding new URLs/endpoints, you **MUST** validate URL security:

```bash
# 1. Run the URL security test
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_project/test_site.py -v
```

#### If the test fails:

```bash
# 2. Export the URL security file to register new URLs
DJANGO_SETTINGS_CLASS=TestSettings ./manage.py export_url_security_file
```

This updates `url_security_spec.csv` and adds new rows with `NEW?` status.

#### 3. Review and validate each new URL

For each `NEW?` entry in `url_security_spec.csv`:

1. **Determine authorization requirements**:
   - Who should access this endpoint?
   - What permission classes are needed?
   - Is authentication required?

2. **Verify implementation**:
   - Check `permission_classes` on the view
   - Ensure proper `Is*/Has*/Can*` permissions are applied
   - Add authorization tests if missing

3. **Update status**: Change `NEW?` to `OK` once validated

```csv
# Example url_security_spec.csv entries
url_pattern,view_name,status,notes
/api/schools/,SchoolViewSet,OK,HasSchoolPermission
/api/schools/{id}/archive/,SchoolViewSet.archive,NEW?,Needs CanArchiveSchool permission
```

#### 4. Re-run the test

```bash
# Should pass after all NEW? statuses are resolved
DJANGO_SETTINGS_CLASS=TestSettings pytest tod_project/test_site.py -v
```

#### Workflow Summary

```
Add new URL → Run test_site.py (fails) → Export URL security file →
Review NEW? entries → Add/verify permissions → Update to OK → Re-run test (passes)
```

**IMPORTANT**: Never change `NEW?` to `OK` without verifying authorization is properly implemented. This is a security gate.

---

## Celery Task Patterns

### Task Definition

```python
from celery import shared_task
from django.db import transaction

@shared_task(bind=True, max_retries=3, default_retry_delay=60)
def refresh_school_stache(self, school_id: int):
    """
    Refresh denormalized counts for a school.

    Args:
        school_id: Primary key of the school to refresh
    """
    from tod_django.schools.models import School

    try:
        school = School.objects.get(pk=school_id)
        school.refresh_stache()
    except School.DoesNotExist:
        # Don't retry for missing data
        return
    except Exception as exc:
        raise self.retry(exc=exc)


@shared_task(bind=True)
def process_bulk_import(self, import_id: int):
    """
    Process bulk data import.

    Uses transaction to ensure atomicity.
    """
    from tod_django.imports.models import BulkImport

    with transaction.atomic():
        import_obj = BulkImport.objects.select_for_update().get(pk=import_id)
        import_obj.status = 'processing'
        import_obj.save(update_fields=['status', 'updated_at'])

        try:
            # Processing logic
            import_obj.process()
            import_obj.status = 'completed'
        except Exception as e:
            import_obj.status = 'failed'
            import_obj.error_message = str(e)
            raise
        finally:
            import_obj.save()
```

### Periodic Tasks

```python
from celery import shared_task
from celery.schedules import crontab

# In celery.py or tasks.py
app.conf.beat_schedule = {
    'refresh-all-school-stats': {
        'task': 'tod_django.schools.tasks.refresh_all_school_stache',
        'schedule': crontab(hour=2, minute=0),  # 2 AM daily
    },
    'cleanup-expired-sessions': {
        'task': 'tod_django.auth_service.tasks.cleanup_sessions',
        'schedule': crontab(hour=3, minute=0),  # 3 AM daily
    },
}


@shared_task
def refresh_all_school_stache():
    """Refresh stache for all active schools."""
    from tod_django.schools.models import School

    for school_id in School.objects.filter(is_active=True).values_list('id', flat=True):
        refresh_school_stache.delay(school_id)
```

---

## Database Query Patterns

### Efficient Querysets

```python
# Select only needed fields
students = Student.objects.only('id', 'name', 'school_id').filter(is_active=True)

# Prefetch related to avoid N+1
classes = Class.objects.prefetch_related(
    'students',
    'teachers',
    Prefetch('assignments', queryset=Assignment.objects.filter(is_active=True))
).filter(school_id=school_id)

# Select related for foreign keys
student = Student.objects.select_related('school', 'user').get(pk=student_id)

# Efficient counting
student_count = Student.objects.filter(school_id=school_id).count()

# Bulk operations
Student.objects.filter(school_id=school_id).update(is_active=False)

# Use iterator for large querysets
for student in Student.objects.filter(school_id=school_id).iterator():
    process_student(student)
```

### Query Annotations

```python
from django.db.models import Count, Avg, F, Q

# Annotate with counts
schools = School.objects.annotate(
    active_student_count=Count('students', filter=Q(students__is_active=True)),
    avg_grade=Avg('students__grade')
)

# F expressions for field references
Assignment.objects.filter(due_date__lt=F('class__end_date'))

# Conditional expressions
from django.db.models import Case, When, Value, CharField

students = Student.objects.annotate(
    status=Case(
        When(grade__gte=10, then=Value('senior')),
        When(grade__gte=8, then=Value('middle')),
        default=Value('junior'),
        output_field=CharField()
    )
)
```

---

## OpenAPI Schema & Frontend Integration (CRITICAL)

Frontend apps consume APIs via generated TypeScript clients from the OpenAPI schema. **Every endpoint consumed by frontend MUST be properly tagged and have well-defined serializers.**

### OpenAPI Tags by Frontend App

| Tag | Frontend App | Usage |
|-----|--------------|-------|
| `frontend-public` | teacher (main app) | Teacher portal endpoints |
| `admin-api` | admin | Admin portal endpoints |
| `student-api` | student | Student portal endpoints |
| `staff-api` | staff | Staff/internal tool endpoints |

### Tagging Endpoints for Frontend

#### ViewSet with Tag

```python
from drf_spectacular.utils import extend_schema

@extend_schema(tags=['frontend-public'])
class SchoolViewSet(viewsets.ModelViewSet):
    """
    Schools API - consumed by teacher frontend.
    """
    queryset = School.objects.all()
    serializer_class = SchoolSerializer
```

#### APIView with Tag

```python
from drf_spectacular.utils import extend_schema

class SchoolDashboardAPIView(APIView):
    @extend_schema(
        tags=['frontend-public'],
        responses={200: SchoolDashboardSerializer}
    )
    def get(self, request, school_pk):
        # ...
        return Response(data)
```

#### Per-Action Tags

```python
class SchoolViewSet(viewsets.ModelViewSet):
    @extend_schema(tags=['frontend-public'])
    def list(self, request):
        # Available to frontend
        pass

    @extend_schema(tags=['admin-api'])
    def destroy(self, request, pk=None):
        # Only available to admin frontend
        pass
```

### Serializer Requirements

For endpoints to generate proper TypeScript types, serializers MUST:

1. **Define all fields explicitly**
2. **Use proper field types**
3. **Include nested serializers for relationships**

```python
# CORRECT: Well-defined serializer
class SchoolSerializer(serializers.ModelSerializer):
    student_count = serializers.IntegerField(source='stache_student_count', read_only=True)
    settings = SchoolSettingsSerializer(read_only=True)  # Nested serializer

    class Meta:
        model = School
        fields = ['id', 'name', 'student_count', 'settings', 'created_at', 'updated_at']


# WRONG: Generates poor TypeScript types
class SchoolSerializer(serializers.ModelSerializer):
    class Meta:
        model = School
        fields = '__all__'  # Avoid - unclear what's included
```

### Response Type Documentation

Always document response types for complex endpoints:

```python
from drf_spectacular.utils import extend_schema, OpenApiResponse

class SchoolStatsAPIView(APIView):
    @extend_schema(
        tags=['frontend-public'],
        responses={
            200: OpenApiResponse(
                response=SchoolStatsSerializer,
                description='School statistics'
            ),
            404: OpenApiResponse(description='School not found'),
        }
    )
    def get(self, request, school_pk):
        pass
```

### Adding New Frontend App

When creating endpoints for a new frontend app:

1. **Define a new tag** (e.g., `new-app-api`)
2. **Update OpenAPI schema generation** to include the tag
3. **Configure frontend client generation** for the new tag
4. **Document the tag** in this file

```python
# 1. Tag your endpoints
@extend_schema(tags=['new-app-api'])
class NewAppViewSet(viewsets.ModelViewSet):
    pass

# 2. Update schema generation config (if tag filtering is used)
# 3. Generate frontend client: pnpm generate:api
```

### Checklist When Adding Frontend-Consumed Endpoints

- [ ] Added appropriate tag (`frontend-public`, `admin-api`, etc.)
- [ ] Serializer has explicit field definitions (no `fields = '__all__'`)
- [ ] Nested relationships use proper serializers
- [ ] Response types documented with `@extend_schema`
- [ ] Regenerated frontend client (`pnpm generate:api`)
- [ ] Frontend can import and use the generated service

---

## API Response Patterns

### Direct Response (No Envelope)

```python
# Standard response - return data directly
class SchoolViewSet(viewsets.ModelViewSet):
    def retrieve(self, request, pk=None):
        school = self.get_object()
        serializer = self.get_serializer(school)
        return Response(serializer.data)  # Direct data, no wrapper

    def list(self, request):
        queryset = self.filter_queryset(self.get_queryset())
        page = self.paginate_queryset(queryset)
        if page is not None:
            serializer = self.get_serializer(page, many=True)
            return self.get_paginated_response(serializer.data)

        serializer = self.get_serializer(queryset, many=True)
        return Response(serializer.data)  # Direct array


# Error responses use HTTP status codes
from rest_framework.exceptions import ValidationError, PermissionDenied

def create(self, request):
    serializer = self.get_serializer(data=request.data)
    if not serializer.is_valid():
        # Returns 400 with error details
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    # Or raise exception
    raise ValidationError({'name': 'Name already exists'})
```

---

## Common Patterns Reference

| Pattern | Location | Usage |
|---------|----------|-------|
| TimeStampedModel | `tod_django.common.models` | Base for all timestamped models |
| Stache pattern | Model fields | Denormalized counts/aggregations |
| ViewSet | CRUD endpoints | Standard resource operations |
| APIView | Custom endpoints | Non-CRUD operations |
| Is*/Has*/Can* | Permissions | Role/permission/action checks |
| Factory | Tests | Test data generation |
| URL Security Spec | `url_security_spec.csv` | Validate new endpoint authorization |
| OpenAPI Tags | `@extend_schema(tags=[...])` | Tag endpoints for frontend consumption |
