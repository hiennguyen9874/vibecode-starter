# User Authentication with JWT - Implementation Plan

**Name:** User Authentication System with JWT Tokens

**Description:** Implement a complete user authentication system with registration, login, password reset, and JWT token management.

---

## Core Principles

1. **Context is King**: Include ALL necessary documentation, examples, and caveats
2. **Validation Loops**: Provide executable tests/lints the AI can run and fix
3. **Information Dense**: Use keywords and patterns from the codebase
4. **Progressive Success**: Start simple, validate, then enhance
5. **Global Rules**: Be sure to follow all rules in CLAUDE.md

---

## Goal

Build a secure, production-ready user authentication system that allows users to register, login, and manage their sessions using JWT tokens. The system should handle password hashing, token refresh, and include password reset functionality.

## Why

- **Business Value**: Enable user accounts and personalized experiences
- **Integration**: Foundation for user-specific features and data isolation
- **Problems Solved**:
  - Secure user identity verification
  - Session management across multiple devices
  - Password recovery without support intervention

## What

A RESTful API for user authentication with the following capabilities:

- User registration with email/password
- Login with JWT token generation
- Token refresh mechanism
- Password reset via email
- Logout (token invalidation)
- Protected routes using JWT middleware

### Success Criteria

- [ ] Users can register with email and password
- [ ] Users can login and receive valid JWT tokens
- [ ] Protected endpoints verify JWT tokens correctly
- [ ] Password reset flow works end-to-end
- [ ] All passwords are properly hashed (bcrypt)
- [ ] Tokens expire after configured time
- [ ] 100% test coverage for auth logic
- [ ] No security vulnerabilities in OWASP top 10

---

## All Needed Context

### Documentation & References

```yaml
# MUST READ - Include these in your context window
- url: https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/
  why: FastAPI JWT implementation patterns and best practices

- url: https://pyjwt.readthedocs.io/en/stable/
  why: PyJWT library usage, token encoding/decoding, expiration

- file: src/api/user_endpoints.py
  why: Existing API endpoint patterns, response format, error handling

- file: src/models/user.py
  why: User model structure, validation patterns

- doc: https://passlib.readthedocs.io/en/stable/lib/passlib.hash.bcrypt.html
  section: Bcrypt configuration and best practices
  critical: Use proper work factor (12+) for production security

- file: src/middleware/auth.py
  why: Pattern for authentication middleware (if exists)
```

### Current Codebase Tree

```bash
.
├── src/
│   ├── api/
│   │   ├── __init__.py
│   │   ├── routes.py
│   │   └── user_endpoints.py
│   ├── models/
│   │   ├── __init__.py
│   │   └── user.py
│   ├── db/
│   │   ├── __init__.py
│   │   └── session.py
│   ├── utils/
│   │   ├── __init__.py
│   │   └── responses.py
│   └── main.py
├── tests/
│   ├── __init__.py
│   └── test_users.py
├── config/
│   └── settings.py
└── requirements.txt
```

### Desired Codebase Tree

```bash
.
├── src/
│   ├── api/
│   │   ├── __init__.py
│   │   ├── routes.py
│   │   ├── user_endpoints.py
│   │   └── auth_endpoints.py         # NEW: Auth API endpoints
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── token.py                  # NEW: Token models/schemas
│   ├── services/
│   │   ├── __init__.py
│   │   └── auth_service.py           # NEW: Auth business logic
│   ├── middleware/
│   │   ├── __init__.py
│   │   └── jwt_auth.py               # NEW: JWT verification middleware
│   ├── db/
│   │   ├── __init__.py
│   │   └── session.py
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── responses.py
│   │   ├── security.py               # NEW: Password hashing, token generation
│   │   └── email.py                  # NEW: Email sending for password reset
│   └── main.py
├── tests/
│   ├── __init__.py
│   ├── test_users.py
│   ├── test_auth_service.py          # NEW: Auth service tests
│   ├── test_auth_endpoints.py        # NEW: Auth API tests
│   └── test_jwt_middleware.py        # NEW: Middleware tests
├── migrations/
│   └── add_password_reset_tokens.sql # NEW: DB migration
├── config/
│   └── settings.py                   # MODIFY: Add JWT config
└── requirements.txt                  # MODIFY: Add new dependencies
```

### Known Gotchas & Library Quirks

```python
# CRITICAL: FastAPI requires async functions for async operations
# Don't mix sync and async - use async for database calls

# GOTCHA: PyJWT decode requires explicit algorithms parameter
# jwt.decode(token, SECRET_KEY, algorithms=["HS256"])

# SECURITY: Never log passwords or tokens
# Use structured logging with sensitive field filtering

# GOTCHA: Passlib bcrypt requires explicit rounds configuration
# pwd_context = CryptContext(schemes=["bcrypt"], bcrypt__rounds=12)

# CRITICAL: Token expiration must be checked on EVERY request
# Don't rely on token lifetime alone - implement blacklisting for logout

# GOTCHA: Email sending is blocking - use background tasks
# background_tasks.add_task(send_email, ...)

# SECURITY: Use constant-time comparison for password verification
# Use pwd_context.verify() not manual comparison
```

---

## Implementation Blueprint

### Data Models and Structure

```python
# src/models/token.py - NEW FILE
from pydantic import BaseModel, EmailStr
from datetime import datetime
from typing import Optional

class TokenData(BaseModel):
    """Data stored in JWT token"""
    user_id: int
    email: EmailStr
    exp: datetime

class Token(BaseModel):
    """Token response schema"""
    access_token: str
    refresh_token: str
    token_type: str = "bearer"

class LoginRequest(BaseModel):
    """Login request schema"""
    email: EmailStr
    password: str

class RegisterRequest(BaseModel):
    """Registration request schema"""
    email: EmailStr
    password: str
    full_name: str

class PasswordResetRequest(BaseModel):
    """Password reset request schema"""
    email: EmailStr

class PasswordResetConfirm(BaseModel):
    """Password reset confirmation schema"""
    token: str
    new_password: str

# src/models/user.py - MODIFY
from sqlalchemy import Column, Integer, String, Boolean, DateTime
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()

class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    email = Column(String, unique=True, index=True, nullable=False)
    hashed_password = Column(String, nullable=False)
    full_name = Column(String)
    is_active = Column(Boolean, default=True)
    created_at = Column(DateTime)

    # NEW: Password reset fields
    reset_token = Column(String, nullable=True)
    reset_token_expires = Column(DateTime, nullable=True)
```

### Implementation Tasks

```yaml
Task 1: Setup Security Utilities
  CREATE: src/utils/security.py
    - Password hashing with bcrypt
    - JWT token generation and verification
    - Password strength validation
    - PATTERN: Use passlib for password hashing
    - CRITICAL: Set bcrypt rounds to 12 minimum

Task 2: Auth Service Layer
  CREATE: src/services/auth_service.py
    - register_user(email, password, full_name)
    - login_user(email, password) -> tokens
    - refresh_token(refresh_token) -> new access_token
    - request_password_reset(email)
    - confirm_password_reset(token, new_password)
    - PATTERN: Follow service pattern from existing codebase
    - GOTCHA: Use async for all database operations

Task 3: JWT Middleware
  CREATE: src/middleware/jwt_auth.py
    - Dependency for protected routes
    - Extract and verify JWT from Authorization header
    - Return current user data
    - PATTERN: FastAPI Depends() pattern
    - CRITICAL: Check token expiration on every request

Task 4: Auth API Endpoints
  CREATE: src/api/auth_endpoints.py
    - POST /auth/register
    - POST /auth/login
    - POST /auth/refresh
    - POST /auth/logout
    - POST /auth/password-reset
    - POST /auth/password-reset/confirm
    - PATTERN: Follow response format from user_endpoints.py
    - INTEGRATE: Use jwt_auth middleware for protected endpoints

Task 5: Email Service
  CREATE: src/utils/email.py
    - send_password_reset_email(email, token)
    - Use FastAPI BackgroundTasks
    - PATTERN: SMTP or email service integration
    - GOTCHA: Don't block requests - use background tasks

Task 6: Database Migration
  CREATE: migrations/add_password_reset_tokens.sql
    - Add reset_token column to users table
    - Add reset_token_expires column
    - Add indexes for performance

Task 7: Configuration
  MODIFY: config/settings.py
    - JWT_SECRET_KEY (from env)
    - JWT_ALGORITHM = "HS256"
    - ACCESS_TOKEN_EXPIRE_MINUTES = 30
    - REFRESH_TOKEN_EXPIRE_DAYS = 7
    - BCRYPT_ROUNDS = 12

Task 8: Route Integration
  MODIFY: src/api/routes.py
    - Include auth router
    - Pattern: app.include_router(auth_router, prefix="/auth", tags=["auth"])

Task 9: Dependencies
  MODIFY: requirements.txt
    - Add: pyjwt[crypto]==2.8.0
    - Add: passlib[bcrypt]==1.7.4
    - Add: python-multipart (for form data)

Task 10: Comprehensive Testing
  CREATE: tests/test_auth_service.py
    - Test all service methods
    - Test password hashing
    - Test token generation/verification

  CREATE: tests/test_auth_endpoints.py
    - Test all endpoints
    - Test authentication flow
    - Test error cases

  CREATE: tests/test_jwt_middleware.py
    - Test token verification
    - Test expired tokens
    - Test invalid tokens
```

### Per-Task Pseudocode

```python
# Task 1: Security Utilities (src/utils/security.py)

from passlib.context import CryptContext
from jose import JWTError, jwt
from datetime import datetime, timedelta

pwd_context = CryptContext(schemes=["bcrypt"], bcrypt__rounds=12)

def hash_password(password: str) -> str:
    """Hash password using bcrypt"""
    # CRITICAL: Never log the password
    return pwd_context.hash(password)

def verify_password(plain_password: str, hashed_password: str) -> bool:
    """Verify password against hash"""
    # SECURITY: Uses constant-time comparison
    return pwd_context.verify(plain_password, hashed_password)

def create_access_token(data: dict, expires_delta: timedelta = None) -> str:
    """Create JWT access token"""
    to_encode = data.copy()

    if expires_delta:
        expire = datetime.utcnow() + expires_delta
    else:
        expire = datetime.utcnow() + timedelta(minutes=15)

    to_encode.update({"exp": expire})

    # GOTCHA: Must specify algorithm explicitly
    encoded_jwt = jwt.encode(
        to_encode,
        settings.JWT_SECRET_KEY,
        algorithm=settings.JWT_ALGORITHM
    )
    return encoded_jwt

def verify_token(token: str) -> dict:
    """Verify and decode JWT token"""
    try:
        # CRITICAL: Must specify algorithms as list
        payload = jwt.decode(
            token,
            settings.JWT_SECRET_KEY,
            algorithms=[settings.JWT_ALGORITHM]
        )
        return payload
    except JWTError:
        # PATTERN: Raise specific exception for token errors
        raise UnauthorizedError("Invalid token")


# Task 2: Auth Service (src/services/auth_service.py)

async def register_user(
    email: str,
    password: str,
    full_name: str,
    db: AsyncSession
) -> User:
    """Register new user"""

    # Step 1: Check if user exists
    existing = await db.execute(
        select(User).where(User.email == email)
    )
    if existing.scalar_one_or_none():
        raise ValidationError("Email already registered")

    # Step 2: Hash password
    hashed_password = hash_password(password)

    # Step 3: Create user
    user = User(
        email=email,
        hashed_password=hashed_password,
        full_name=full_name,
        created_at=datetime.utcnow()
    )

    db.add(user)
    await db.commit()
    await db.refresh(user)

    return user

async def login_user(
    email: str,
    password: str,
    db: AsyncSession
) -> Token:
    """Authenticate user and return tokens"""

    # Step 1: Get user
    result = await db.execute(
        select(User).where(User.email == email)
    )
    user = result.scalar_one_or_none()

    if not user:
        # SECURITY: Don't reveal if email exists
        raise UnauthorizedError("Invalid credentials")

    # Step 2: Verify password
    if not verify_password(password, user.hashed_password):
        raise UnauthorizedError("Invalid credentials")

    # Step 3: Check if active
    if not user.is_active:
        raise UnauthorizedError("Account disabled")

    # Step 4: Generate tokens
    access_token = create_access_token(
        data={"user_id": user.id, "email": user.email},
        expires_delta=timedelta(minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES)
    )

    refresh_token = create_access_token(
        data={"user_id": user.id, "email": user.email},
        expires_delta=timedelta(days=settings.REFRESH_TOKEN_EXPIRE_DAYS)
    )

    return Token(
        access_token=access_token,
        refresh_token=refresh_token
    )


# Task 3: JWT Middleware (src/middleware/jwt_auth.py)

from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

security = HTTPBearer()

async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: AsyncSession = Depends(get_db)
) -> User:
    """Dependency to get current authenticated user"""

    # Step 1: Extract token
    token = credentials.credentials

    # Step 2: Verify token
    try:
        payload = verify_token(token)
        user_id = payload.get("user_id")
        if user_id is None:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Invalid token"
            )
    except JWTError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid token"
        )

    # Step 3: Get user from database
    result = await db.execute(
        select(User).where(User.id == user_id)
    )
    user = result.scalar_one_or_none()

    if user is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="User not found"
        )

    return user


# Task 4: Auth Endpoints (src/api/auth_endpoints.py)

from fastapi import APIRouter, Depends, BackgroundTasks

router = APIRouter()

@router.post("/register", response_model=Token)
async def register(
    request: RegisterRequest,
    db: AsyncSession = Depends(get_db)
):
    """Register new user and return tokens"""

    # Create user
    user = await register_user(
        email=request.email,
        password=request.password,
        full_name=request.full_name,
        db=db
    )

    # Auto-login after registration
    tokens = await login_user(
        email=request.email,
        password=request.password,
        db=db
    )

    return tokens

@router.post("/login", response_model=Token)
async def login(
    request: LoginRequest,
    db: AsyncSession = Depends(get_db)
):
    """Login user and return tokens"""
    return await login_user(
        email=request.email,
        password=request.password,
        db=db
    )

@router.post("/password-reset")
async def request_password_reset(
    request: PasswordResetRequest,
    background_tasks: BackgroundTasks,
    db: AsyncSession = Depends(get_db)
):
    """Request password reset email"""

    # Generate reset token
    token = await create_password_reset_token(request.email, db)

    # Send email in background
    # GOTCHA: Use background tasks to avoid blocking
    background_tasks.add_task(
        send_password_reset_email,
        email=request.email,
        token=token
    )

    # SECURITY: Always return success to avoid email enumeration
    return {"message": "Password reset email sent"}

@router.get("/me", response_model=UserResponse)
async def get_current_user_info(
    current_user: User = Depends(get_current_user)
):
    """Get current authenticated user info"""
    return current_user
```

### Integration Points

```yaml
DATABASE:
  - migration: |
      ALTER TABLE users ADD COLUMN reset_token VARCHAR(255);
      ALTER TABLE users ADD COLUMN reset_token_expires TIMESTAMP;
      CREATE INDEX idx_users_reset_token ON users(reset_token);
  - location: migrations/add_password_reset_tokens.sql

CONFIG:
  - add to: config/settings.py
  - variables:
      - JWT_SECRET_KEY: str = os.getenv("JWT_SECRET_KEY")
      - JWT_ALGORITHM: str = "HS256"
      - ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
      - REFRESH_TOKEN_EXPIRE_DAYS: int = 7
      - BCRYPT_ROUNDS: int = 12
  - env file: .env
      - JWT_SECRET_KEY=<generate-with-openssl-rand>
      - SMTP_HOST=smtp.gmail.com
      - SMTP_PORT=587

ROUTES:
  - add to: src/api/routes.py
  - pattern: |
      from api.auth_endpoints import router as auth_router
      app.include_router(auth_router, prefix="/auth", tags=["authentication"])

DEPENDENCIES:
  - add to: requirements.txt
  - packages:
      - pyjwt[crypto]==2.8.0
      - passlib[bcrypt]==1.7.4
      - python-multipart==0.0.6
      - python-jose[cryptography]==3.3.0
```

---

## Validation Loop

### Level 1: Syntax & Style

```bash
# Python linting and type checking
ruff check src/services/auth_service.py --fix
ruff check src/utils/security.py --fix
ruff check src/middleware/jwt_auth.py --fix
ruff check src/api/auth_endpoints.py --fix

# Type checking
mypy src/services/auth_service.py
mypy src/utils/security.py
mypy src/middleware/jwt_auth.py

# Expected: No errors. If errors, READ the error message and fix.
```

### Level 2: Unit Tests

```python
# tests/test_auth_service.py

import pytest
from src.services.auth_service import register_user, login_user
from src.utils.security import hash_password, verify_password

@pytest.mark.asyncio
async def test_register_user_success(db_session):
    """Successfully register a new user"""
    user = await register_user(
        email="test@example.com",
        password="SecurePassword123!",
        full_name="Test User",
        db=db_session
    )

    assert user.email == "test@example.com"
    assert user.full_name == "Test User"
    assert user.hashed_password != "SecurePassword123!"
    assert verify_password("SecurePassword123!", user.hashed_password)

@pytest.mark.asyncio
async def test_register_duplicate_email(db_session):
    """Registration fails with duplicate email"""
    await register_user("test@example.com", "pass123", "User 1", db_session)

    with pytest.raises(ValidationError, match="already registered"):
        await register_user("test@example.com", "pass456", "User 2", db_session)

@pytest.mark.asyncio
async def test_login_success(db_session):
    """Successfully login with correct credentials"""
    await register_user("test@example.com", "password123", "Test", db_session)

    tokens = await login_user("test@example.com", "password123", db_session)

    assert tokens.access_token is not None
    assert tokens.refresh_token is not None
    assert tokens.token_type == "bearer"

@pytest.mark.asyncio
async def test_login_wrong_password(db_session):
    """Login fails with wrong password"""
    await register_user("test@example.com", "password123", "Test", db_session)

    with pytest.raises(UnauthorizedError, match="Invalid credentials"):
        await login_user("test@example.com", "wrongpassword", db_session)

@pytest.mark.asyncio
async def test_login_nonexistent_user(db_session):
    """Login fails for non-existent user"""
    with pytest.raises(UnauthorizedError, match="Invalid credentials"):
        await login_user("notexist@example.com", "password", db_session)

# tests/test_auth_endpoints.py

@pytest.mark.asyncio
async def test_register_endpoint(client):
    """POST /auth/register creates user and returns tokens"""
    response = await client.post("/auth/register", json={
        "email": "newuser@example.com",
        "password": "SecurePass123!",
        "full_name": "New User"
    })

    assert response.status_code == 200
    data = response.json()
    assert "access_token" in data
    assert "refresh_token" in data

@pytest.mark.asyncio
async def test_login_endpoint(client, test_user):
    """POST /auth/login returns tokens"""
    response = await client.post("/auth/login", json={
        "email": test_user.email,
        "password": "knownpassword"
    })

    assert response.status_code == 200
    data = response.json()
    assert "access_token" in data

@pytest.mark.asyncio
async def test_protected_endpoint_requires_auth(client):
    """Protected endpoint returns 401 without token"""
    response = await client.get("/auth/me")
    assert response.status_code == 401

@pytest.mark.asyncio
async def test_protected_endpoint_with_valid_token(client, auth_token):
    """Protected endpoint works with valid token"""
    response = await client.get(
        "/auth/me",
        headers={"Authorization": f"Bearer {auth_token}"}
    )
    assert response.status_code == 200
```

Run tests:

```bash
pytest tests/test_auth_service.py -v
pytest tests/test_auth_endpoints.py -v

# If failing: Read error, understand root cause, fix code, re-run
# NEVER mock just to pass - fix the actual issue
```

### Level 3: Integration Test

```bash
# Start the service
uvicorn src.main:app --reload

# Test registration
curl -X POST http://localhost:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePass123!",
    "full_name": "Test User"
  }'

# Expected response:
# {
#   "access_token": "eyJ...",
#   "refresh_token": "eyJ...",
#   "token_type": "bearer"
# }

# Test login
curl -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePass123!"
  }'

# Test protected endpoint
TOKEN="<access_token_from_above>"
curl -X GET http://localhost:8000/auth/me \
  -H "Authorization: Bearer $TOKEN"

# Expected: User data returned
```

### Level 4: Security Testing

```bash
# Test password hashing
python -c "
from src.utils.security import hash_password, verify_password
pwd = 'test123'
hashed = hash_password(pwd)
print(f'Hashed: {hashed}')
print(f'Verify: {verify_password(pwd, hashed)}')
print(f'Different on each hash: {hash_password(pwd) != hash_password(pwd)}')
"

# Test token expiration
python -c "
from src.utils.security import create_access_token, verify_token
from datetime import timedelta
import time

token = create_access_token({'user_id': 1}, timedelta(seconds=1))
print(f'Token created: {token}')
print(f'Immediate verify: {verify_token(token)}')
time.sleep(2)
try:
    verify_token(token)
    print('ERROR: Expired token was accepted!')
except:
    print('SUCCESS: Expired token rejected')
"
```

---

## Final Validation Checklist

- [ ] All unit tests pass: `pytest tests/ -v`
- [ ] No linting errors: `ruff check src/`
- [ ] No type errors: `mypy src/`
- [ ] Registration endpoint works: `curl POST /auth/register`
- [ ] Login endpoint works: `curl POST /auth/login`
- [ ] Protected endpoints require valid JWT
- [ ] Expired tokens are rejected
- [ ] Invalid tokens return 401
- [ ] Passwords are properly hashed (bcrypt)
- [ ] Password reset flow works end-to-end
- [ ] All error cases return appropriate status codes
- [ ] No sensitive data in logs
- [ ] Environment variables documented
- [ ] Database migration tested
- [ ] API documentation updated

---

## Anti-Patterns to Avoid

- ❌ Don't store passwords in plain text
- ❌ Don't log passwords or tokens
- ❌ Don't reveal if email exists in error messages
- ❌ Don't use weak password hashing (MD5, SHA1)
- ❌ Don't hardcode JWT secret key
- ❌ Don't skip token expiration checks
- ❌ Don't use synchronous code in async context
- ❌ Don't send emails synchronously (use background tasks)
- ❌ Don't trust client-provided user IDs (get from token)
- ❌ Don't expose internal error details to clients

---

## Notes & Gotchas

### Implementation Tips

- Use FastAPI's `Depends()` for clean dependency injection
- JWT middleware should be a reusable dependency
- Follow existing error handling patterns in codebase
- Use background tasks for email sending
- Store JWT secret in environment variables, never commit

### Performance Considerations

- Bcrypt is intentionally slow - use appropriate work factor (12)
- Cache user lookups if needed (with short TTL)
- Consider token blacklisting strategy for logout
- Database indexes on email and reset_token fields

### Security Notes

- Use HTTPS in production (JWT over HTTP is insecure)
- Implement rate limiting on login endpoint
- Consider adding 2FA for sensitive operations
- Rotate JWT secrets periodically
- Implement account lockout after failed login attempts
- Validate password strength (length, complexity)

### Future Enhancements

- OAuth2 social login (Google, GitHub)
- Two-factor authentication (TOTP)
- Session management and device tracking
- Email verification for new registrations
- Account deletion with data export

---

_This PRP is a living document. Update as implementation progresses and new information emerges._

**Created:** 2025-10-06  
**Last Updated:** 2025-10-06  
**Status:** Draft  
**Assigned To:** AI Agent / Backend Team
