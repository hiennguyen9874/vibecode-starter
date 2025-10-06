# [Feature Name] - Implementation Plan

**Name:** Base PRP Template v2 - Context-Rich with Validation Loops

**Description:** Template optimized for AI agents to implement features with sufficient context and self-validation capabilities to achieve working code through iterative refinement.

---

## Core Principles

1. **Context is King**: Include ALL necessary documentation, examples, and caveats
2. **Validation Loops**: Provide executable tests/lints the AI can run and fix
3. **Information Dense**: Use keywords and patterns from the codebase
4. **Progressive Success**: Start simple, validate, then enhance
5. **Global Rules**: Be sure to follow all rules in CLAUDE.md

---

## Goal

[What needs to be built - be specific about the end state and desires]

## Why

- [Business value and user impact]
- [Integration with existing features]
- [Problems this solves and for whom]

## What

[User-visible behavior and technical requirements]

### Success Criteria

- [ ] [Specific measurable outcome 1]
- [ ] [Specific measurable outcome 2]
- [ ] [Specific measurable outcome 3]

---

## All Needed Context

### Documentation & References

List all context needed to implement the feature:

```yaml
# MUST READ - Include these in your context window
- url: [Official API docs URL]
  why: [Specific sections/methods you'll need]

- file: [path/to/example.py]
  why: [Pattern to follow, gotchas to avoid]

- doc: [Library documentation URL]
  section: [Specific section about common pitfalls]
  critical: [Key insight that prevents common errors]

- docfile: [PRPs/ai_docs/file.md]
  why: [docs that the user has pasted in to the project]
```

### Current Codebase Tree

Run `tree` in the root of the project to get an overview:

```bash
# Current structure
.
├── src/
│   ├── api/
│   ├── models/
│   └── utils/
└── tests/
```

### Desired Codebase Tree

Files to be added and their responsibilities:

```bash
# After implementation
.
├── src/
│   ├── api/
│   │   └── new_endpoints.py      # [Responsibility]
│   ├── models/
│   │   └── new_model.py          # [Responsibility]
│   ├── services/
│   │   └── new_service.py        # [Responsibility]
│   └── utils/
└── tests/
    └── test_new_feature.py       # [Responsibility]
```

### Known Gotchas & Library Quirks

```python
# CRITICAL: [Library name] requires [specific setup]
# Example: FastAPI requires async functions for endpoints
# Example: This ORM doesn't support batch inserts over 1000 records
# Example: We use pydantic v2 - check migration guide for v1 differences
# Example: [Your specific gotchas here]
```

---

## Implementation Blueprint

### Data Models and Structure

Create the core data models to ensure type safety and consistency:

```python
# Examples:
# - ORM models (SQLAlchemy, Django, etc.)
# - Pydantic models
# - Pydantic schemas
# - Pydantic validators
# - TypeScript interfaces/types

# Example structure:
from pydantic import BaseModel, validator

class FeatureRequest(BaseModel):
    param: str

    @validator('param')
    def validate_param(cls, v):
        # Validation logic
        return v

class FeatureResponse(BaseModel):
    status: str
    data: dict
```

### Implementation Tasks

Complete these tasks in order:

```yaml
Task 1: [Task Title]
  MODIFY: src/existing_module.py
    - FIND pattern: "class OldImplementation"
    - INJECT after line containing "def __init__"
    - PRESERVE existing method signatures

  CREATE: src/new_feature.py
    - MIRROR pattern from: src/similar_feature.py
    - MODIFY class name and core logic
    - KEEP error handling pattern identical

Task 2: [Task Title]
  CREATE: src/services/feature_service.py
    - Implement core business logic
    - Follow service pattern from: src/services/user_service.py
    - Add error handling and logging

Task 3: [Task Title]
  MODIFY: src/api/routes.py
    - Add new router
    - Pattern: router.include_router(feature_router, prefix='/feature')

  CREATE: src/api/feature_endpoints.py
    - Define API endpoints
    - Use existing authentication middleware
    - Follow response format from: src/api/user_endpoints.py

Task 4: [Task Title]
  CREATE: tests/test_new_feature.py
    - Unit tests for all functions
    - Integration tests for API
    - Edge cases and error handling

# ... (add more tasks as needed)
```

### Per-Task Pseudocode

Add detailed pseudocode for complex tasks:

```python
# Task 1: Core Feature Implementation
# Pseudocode with CRITICAL details - don't write entire code

async def new_feature(param: str) -> Result:
    """
    PATTERN: Always validate input first (see src/validators.py)
    GOTCHA: This library requires connection pooling
    CRITICAL: API returns 429 if >10 req/sec
    """

    # Step 1: Input validation
    validated = validate_input(param)  # raises ValidationError

    # Step 2: Database operation with connection pooling
    async with get_connection() as conn:  # see src/db/pool.py

        # Step 3: Use existing retry decorator
        @retry(attempts=3, backoff=exponential)
        async def _inner():
            # Rate limiting
            await rate_limiter.acquire()
            return await external_api.call(validated)

        result = await _inner()

    # Step 4: Format response using standard pattern
    return format_response(result)  # see src/utils/responses.py
```

### Integration Points

```yaml
DATABASE:
  - migration: "Add column 'feature_enabled' to users table"
  - index: "CREATE INDEX idx_feature_lookup ON users(feature_id)"
  - script: "migrations/add_feature_column.sql"

CONFIG:
  - add to: config/settings.py
  - pattern: "FEATURE_TIMEOUT = int(os.getenv('FEATURE_TIMEOUT', '30'))"
  - env vars: ["FEATURE_TIMEOUT", "FEATURE_API_KEY"]

ROUTES:
  - add to: src/api/routes.py
  - pattern: "router.include_router(feature_router, prefix='/feature')"
  - auth: "Use existing JWT middleware"

DEPENDENCIES:
  - add to: requirements.txt / package.json / pyproject.toml
  - packages: ["library-name==1.2.3", "another-lib>=2.0.0"]
```

---

## Validation Loop

### Level 1: Syntax & Style

Run these FIRST - fix any errors before proceeding:

```bash
# Python example
ruff check src/new_feature.py --fix  # Auto-fix what's possible
mypy src/new_feature.py              # Type checking

# JavaScript/TypeScript example
eslint src/new_feature.ts --fix
tsc --noEmit

# Expected: No errors. If errors, READ the error and fix.
```

### Level 2: Unit Tests

Create tests for each new feature/file/function using existing test patterns:

```python
# CREATE test_new_feature.py with these test cases:

def test_happy_path():
    """Basic functionality works"""
    result = new_feature("valid_input")
    assert result.status == "success"
    assert result.data is not None

def test_validation_error():
    """Invalid input raises ValidationError"""
    with pytest.raises(ValidationError) as exc:
        new_feature("")
    assert "param" in str(exc.value)

def test_external_api_timeout():
    """Handles timeouts gracefully"""
    with mock.patch('external_api.call', side_effect=TimeoutError):
        result = new_feature("valid")
        assert result.status == "error"
        assert "timeout" in result.message

def test_rate_limiting():
    """Rate limiter prevents excessive calls"""
    # Test that rate limiter is applied
    pass

def test_database_error():
    """Database errors are handled properly"""
    with mock.patch('get_connection', side_effect=DatabaseError):
        result = new_feature("valid")
        assert result.status == "error"
```

Run and iterate until passing:

```bash
# Python
pytest test_new_feature.py -v
# or: uv run pytest test_new_feature.py -v

# JavaScript/TypeScript
npm test
# or: jest test_new_feature.test.ts

# If failing: Read error, understand root cause, fix code, re-run
# NEVER mock just to pass - fix the actual issue
```

### Level 3: Integration Test

```bash
# Start the service
python -m src.main --dev
# or: uv run python -m src.main --dev
# or: npm run dev

# Test the endpoint
curl -X POST http://localhost:8000/feature \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"param": "test_value"}'

# Expected response:
# {
#   "status": "success",
#   "data": {...}
# }

# If error: Check logs at logs/app.log for stack trace
# Or: docker logs <container-name>
```

### Level 4: End-to-End Test

```bash
# Run full test suite
pytest tests/ -v --cov=src
# or: npm run test:e2e

# Check coverage
coverage report
# or: npm run coverage

# Expected: >80% coverage for new code
```

---

## Final Validation Checklist

Before marking as complete:

- [ ] All unit tests pass: `pytest tests/ -v`
- [ ] No linting errors: `ruff check src/` or `eslint src/`
- [ ] No type errors: `mypy src/` or `tsc --noEmit`
- [ ] Integration test successful: [specific curl/command]
- [ ] E2E tests pass: [specific command]
- [ ] Error cases handled gracefully
- [ ] Logs are informative but not verbose
- [ ] Documentation updated (API docs, README, etc.)
- [ ] Database migrations created and tested
- [ ] Environment variables documented
- [ ] Performance is acceptable (if applicable)
- [ ] Security considerations addressed

---

## Anti-Patterns to Avoid

- ❌ Don't create new patterns when existing ones work
- ❌ Don't skip validation because "it should work"
- ❌ Don't ignore failing tests - fix them
- ❌ Don't use sync functions in async context (or vice versa)
- ❌ Don't hardcode values that should be config
- ❌ Don't catch all exceptions - be specific
- ❌ Don't duplicate code - extract common patterns
- ❌ Don't skip error handling for "happy path only"
- ❌ Don't commit without running linter/formatter
- ❌ Don't merge without all tests passing

---

## Notes & Gotchas

### Implementation Tips

- [Tip 1: e.g., "Use existing authentication middleware, don't create new"]
- [Tip 2: e.g., "Check rate limits before making external API calls"]
- [Tip 3: e.g., "Always use connection pooling for database operations"]

### Performance Considerations

- [Consideration 1: e.g., "This endpoint will be called frequently - optimize query"]
- [Consideration 2: e.g., "Cache results for 5 minutes to reduce load"]

### Security Notes

- [Note 1: e.g., "Validate and sanitize all user input"]
- [Note 2: e.g., "Don't log sensitive data (passwords, tokens, etc.)"]

### Future Enhancements

- [Enhancement 1: e.g., "Add webhook support in v2"]
- [Enhancement 2: e.g., "Consider batch processing for large datasets"]

---

_This PRP is a living document. Update as implementation progresses and new information emerges._

**Created:** [YYYY-MM-DD]  
**Last Updated:** [YYYY-MM-DD]  
**Status:** [Draft | In Progress | Under Review | Complete]  
**Assigned To:** [Team/Person or AI Agent]
