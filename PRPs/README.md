# Project Requirement Plans (PRPs)

This directory contains implementation plans generated from requirements documents.

## What is a PRP?

A PRP (Project Requirement Plan) is a comprehensive, context-rich implementation plan optimized for AI agents to implement features with sufficient context and self-validation capabilities. It bridges the gap between requirements and working code through iterative refinement.

Key components:

- **Context is King**: All necessary documentation, examples, and caveats
- **Validation Loops**: Executable tests/lints the AI can run and fix
- **Information Dense**: Keywords and patterns from the codebase
- **Progressive Success**: Start simple, validate, then enhance
- Research findings and best practices
- Technical architecture and design
- Step-by-step implementation tasks
- Integration points and file changes
- Testing strategy and validation gates
- Success criteria and completion checklist

## PRP Structure

Each PRP follows this skeleton:

### 1. Overview

- Brief summary of the feature
- Link to requirements document (INITIAL.md)

### 2. Requirements Summary

- Key objectives extracted from requirements
- Success criteria
- Constraints and considerations

### 3. Research Findings

- **Best Practices**: Industry standards and patterns
- **References**: Documentation, articles, examples
- **Architectural Decisions**: Key technical choices and rationale

### 4. Implementation Tasks

Broken down by phase with specific IDs:

**Phase 1: Foundation**

- Task 1.1: [Description] - ID: task-1-1
- Task 1.2: [Description] - ID: task-1-2

**Phase 2: Core Features**

- Task 2.1: [Description] - ID: task-2-1
- Task 2.2: [Description] - ID: task-2-2

**Phase 3: Integration & Polish**

- Task 3.1: [Description] - ID: task-3-1
- Task 3.2: [Description] - ID: task-3-2

### 5. Integration Points

- **Files to Modify**: List of existing files to change
- **Files to Create**: List of new files to add
- **Configuration Changes**: Any config updates needed

### 6. Technical Design

- Component architecture
- Data flow diagrams (ASCII art)
- API contracts
- Database schema changes

### 7. Dependencies/Libraries

- New packages to install
- Version requirements
- Compatibility considerations

### 8. Testing Strategy

- Unit tests to write
- Integration tests needed
- E2E test scenarios
- Coverage goals

### 9. Validation Gates

Commands to run at each phase:

```bash
# Syntax/Linting
[command]

# Type Checking
[command]

# Tests
[command]

# Build/Run
[command]
```

### 10. Success Criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] All tests passing
- [ ] Documentation complete

### 11. Notes

- Implementation tips
- Gotchas to watch out for
- Performance considerations

## Using the PRP Template

### Option 1: AI-Generated PRP (Recommended)

```bash
/create-plan INITIAL.md
```

This command will:

1. Read the requirements from INITIAL.md
2. Conduct research (web + codebase analysis)
3. Design the technical solution
4. Generate a PRP file using TEMPLATE.md structure
5. Create corresponding tasks in `kb/tasks.md`
6. Link the PRP in `kb/index.md`

### Option 2: Manual PRP Creation

1. Copy `TEMPLATE.md` to create a new PRP:

   ```bash
   cp PRPs/TEMPLATE.md PRPs/my-feature.md
   ```

2. Fill in all sections, especially:

   - **Goal**: Be specific about end state
   - **All Needed Context**: List ALL docs, files, gotchas
   - **Implementation Tasks**: Break into ordered steps
   - **Validation Loop**: Provide executable commands
   - **Per-Task Pseudocode**: Include CRITICAL details

3. See `example-user-authentication.md` for a complete working example

### Template Sections Explained

- **Core Principles**: Keep these - they guide AI implementation
- **Goal/Why/What**: Clear problem statement and scope
- **All Needed Context**: CRITICAL - include everything needed
  - Documentation URLs with specific sections
  - File paths with reasons why to read them
  - Known gotchas and library quirks
- **Data Models**: Define all schemas upfront
- **Implementation Tasks**: Step-by-step in YAML format
- **Per-Task Pseudocode**: Not full code, but CRITICAL patterns
- **Validation Loop**: 4 levels (syntax → unit → integration → e2e)
- **Anti-Patterns**: Common mistakes to avoid

## Executing a PRP

```bash
/execute-plan PRPs/[feature-name].md
```

This command will:

1. Parse the PRP and load all tasks
2. Execute tasks one by one following dependencies
3. Update task status in `kb/tasks.md`
4. Run validation gates at each phase
5. Log results in `kb/validation.md`
6. Mark tasks as complete when validated

## PRP Naming Convention

- Use kebab-case: `feature-name.md`
- Be descriptive: `user-authentication.md` not `auth.md`
- Include scope if needed: `api-user-endpoints.md`

## Example PRPs

### Available Examples

- **`TEMPLATE.md`** - The base template with all sections explained
- **`example-user-authentication.md`** - Complete real-world example showing:
  - JWT authentication implementation
  - Context-rich documentation references
  - Detailed validation loops
  - Security considerations
  - Step-by-step implementation tasks

### How to Use Examples

1. **Start with TEMPLATE.md** to understand the structure
2. **Study example-user-authentication.md** to see it in practice
3. **Copy patterns** that fit your use case
4. **Adapt to your specific needs** - every PRP is unique

### Creating Your Own Examples

As you build features, save successful PRPs as examples:

```bash
# Good examples to create:
- example-api-endpoint.md      # REST API patterns
- example-database-migration.md # DB schema changes
- example-background-job.md     # Async task processing
- example-frontend-component.md # UI component patterns
```

## Best Practices

1. **Start with `/create-plan`** - Don't write PRPs manually
2. **Link to research** - Reference `kb/research.md` findings
3. **Break down tasks** - Each task should be 30-60 min of work
4. **Include validation** - Every phase should have verification steps
5. **Update as needed** - PRPs can be refined during execution
6. **Document decisions** - Record "why" not just "what"

## Integration with KB

PRPs are linked in the Knowledge Base:

- **`kb/index.md`**: Lists all PRPs with summaries
- **`kb/tasks.md`**: Contains tasks from all PRPs
- **`kb/research.md`**: Referenced for patterns and conventions
- **`kb/decisions.md`**: Records architectural choices from PRPs
- **`kb/validation.md`**: Logs validation results per PRP

## Workflow Summary

```
INITIAL.md → /create-plan → PRP → /execute-plan → Implementation → Validation → Done
                ↓                       ↓               ↓              ↓
           kb/research.md          kb/tasks.md    Code Changes   kb/validation.md
```

---

_PRPs are living documents that can be updated during implementation as new information emerges._
