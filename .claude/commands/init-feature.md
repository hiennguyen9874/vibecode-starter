---
description: Create or update INITIAL.md (Feature Requirements Document) with guided prompts for comprehensive feature specification
argument-hint: [optional: feature-name or brief description]
---

# /init-feature — Feature Requirements Initialization

Create a comprehensive `INITIAL.md` requirements document for your feature. This command guides you through defining objectives, examples, technical specs, and success criteria.

## Purpose

Generate a well-structured requirements document that:

- Clearly defines feature objectives and scope
- Provides concrete examples and use cases
- Specifies technical requirements
- Sets measurable success criteria
- Considers performance, security, and scalability

## Process

### Step 1 — Gather Feature Context

**If `$ARGUMENTS` provided:**

- Use as initial feature description/name
- Extract key concepts and objectives

**If no arguments:**

- Ask user to describe the feature in 1-2 sentences
- Identify primary user problem being solved

### Step 2 — Define Feature Scope

Ask guiding questions to populate INITIAL.md:

**Feature Overview:**

- What is the primary goal of this feature?
- Who are the target users?
- What problem does this solve?

**User Stories:**

- What actions will users take?
- What are the expected outcomes?
- Are there different user roles/personas?

**Success Criteria:**

- How will we know this feature is successful?
- What metrics will we measure?
- What is the minimum viable implementation?

### Step 3 — Gather Examples & Use Cases

**For each main use case:**

- What is the input? (Data, user action, trigger)
- What is the expected output?
- What is the flow of operations?
- What are edge cases?

**Ask for:**

- 2-3 concrete examples with actual data
- Happy path scenarios
- Error/edge case scenarios

### Step 4 — Technical Requirements

**Languages & Frameworks:**

- What tech stack is being used?
- Are there existing patterns to follow?
- Any new libraries needed?

**Integration Points:**

- What systems/APIs need to integrate?
- What existing components are affected?
- Database changes required?

**API/Interface Specs:**

- Endpoint definitions or function signatures
- Request/response formats
- Authentication requirements

**Data Models:**

- What entities/models are needed?
- Relationships between entities
- Validation rules

### Step 5 — Other Considerations

**Performance:**

- Response time requirements
- Scalability needs
- Expected load/traffic

**Security:**

- Authentication/authorization
- Data protection requirements
- Compliance considerations

**Testing:**

- Unit test coverage expectations
- Integration test scenarios
- E2E test requirements

**Documentation:**

- API documentation needs
- User documentation
- Developer documentation

### Step 6 — Generate INITIAL.md

Create/update `INITIAL.md` with collected information using the standard template:

```markdown
# [Feature Name] - Requirements Document

## FEATURE

### Overview

[Brief description]

### Objectives

- [Primary objective 1]
- [Primary objective 2]

### User Stories

1. As a [user type], I want to [action] so that [benefit]

### Success Criteria

- [ ] [Measurable criterion]

## EXAMPLES

### Use Case 1: [Name]

**Input:** ...
**Expected Output:** ...
**Flow:** ...

## DOCUMENTATION

### Technical Requirements

[Languages, frameworks, dependencies]

### API/Interface Specifications

[Endpoints, functions, signatures]

### Data Models

[Schemas, types]

## OTHER CONSIDERATIONS

### Performance Requirements

[Response time, scale]

### Security Considerations

[Auth, data protection]

### Testing Strategy

[Unit, integration, E2E]
```

### Step 7 — Review & Next Steps

**Review with user:**

- Is the scope clear and well-defined?
- Are examples concrete and comprehensive?
- Are technical requirements complete?
- Are success criteria measurable?

**Suggest improvements:**

- Break down if scope too large
- Add missing examples
- Clarify vague requirements
- Add missing technical details

**Next steps:**

- Save `INITIAL.md`
- Suggest running: `/create-plan INITIAL.md`
- Or if project not initialized: `/primer` first

## Output

- `INITIAL.md` created or updated with comprehensive requirements
- Clear feature scope and objectives
- Concrete examples and use cases
- Technical specifications
- Success criteria defined

## Tips for Good Requirements

### Be Specific

❌ "Make it fast"  
✅ "Response time < 200ms for 95th percentile"

### Include Examples

❌ "Users can search"  
✅ "User enters 'python tutorial' → Returns top 10 matching courses sorted by relevance"

### Define Success

❌ "Feature works"  
✅ "Users can complete checkout in < 3 clicks with 99% success rate"

### Consider Edge Cases

❌ "Process user input"  
✅ "Handle: empty input, special characters, very long strings (>1000 chars), unicode"

### Specify Integrations

❌ "Connect to database"  
✅ "Query PostgreSQL users table via existing connection pool, use read replica for lookups"

## Interactive Mode

When running without arguments, use interactive prompts:

```
🎯 Feature Initialization

What feature are you building?
> User authentication with JWT

Who is the primary user?
> Application users who need secure access

What problem does this solve?
> Enables user accounts and personalized experiences

[Continue with guided questions...]
```

## Quick Start Mode

When running with arguments, use provided context:

```bash
# With description
/init-feature "Add user authentication with JWT tokens"

# Will extract:
- Feature: User Authentication
- Technology: JWT tokens
- Scope: Add (new feature)
```

## Validation

Before finalizing INITIAL.md, check:

- [ ] Feature scope is clear and bounded
- [ ] At least 2 concrete examples provided
- [ ] Technical requirements specified
- [ ] Success criteria are measurable
- [ ] Performance/security considerations addressed
- [ ] Testing strategy outlined

## Common Patterns

### API Feature

- Focus on endpoints, request/response formats
- Include authentication requirements
- Specify error responses
- Provide curl examples

### UI Component

- Include mockups or ASCII art layouts
- Specify user interactions
- Define states (loading, error, success)
- Accessibility requirements

### Data Processing

- Input/output formats clearly defined
- Performance requirements specified
- Error handling strategy
- Scalability considerations

### Integration

- Both systems clearly identified
- Authentication mechanism specified
- Data mapping defined
- Retry/fallback strategy

---

**Usage:**

```bash
# Interactive mode
/init-feature

# Quick mode with context
/init-feature "Add payment processing with Stripe"

# Update existing
/init-feature "Enhance existing auth system with 2FA"
```

**After creation, run:**

```bash
/create-plan INITIAL.md
```
