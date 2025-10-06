# Knowledge Base (KB)

This directory contains the file-based Knowledge Base for the project, serving as the Single Source of Truth for research, tasks, decisions, and validation.

## Structure

```
kb/
├── README.md          # This file
├── index.md          # KB table of contents and overview
├── tasks.md          # Task board with status tracking
├── research.md       # Research findings from codebase and web
├── decisions.md      # Architectural Decision Records (ADR)
└── validation.md     # Test results and validation logs
```

## Files Overview

### `index.md`

Main entry point for the KB. Contains:

- Links to all KB files
- Context components overview
- List of PRPs (Project Requirement Plans)
- Latest research summaries with anchors

### `tasks.md`

Task board in markdown table format:

- Columns: ID | Title | Status | Priority | Assignee | Dependencies | Notes
- Statuses: `todo` → `doing` → `review` → `done`
- Only 1 task should be in `doing` status at a time

### `research.md`

Research log with timestamped entries:

- Codebase analysis results from `codebase-analyst` agent
- Web research findings
- Pattern discoveries
- Similar implementations
- Validation commands

### `decisions.md`

Architectural Decision Records (ADR):

- Context, decision, consequences format
- Records why technical choices were made
- Tracks deprecated decisions
- Documents alternatives considered

### `validation.md`

Test and validation logs:

- Test execution results
- Coverage reports
- Linter/type checker outputs
- Issues found and fixes applied
- Timestamped sessions

## Usage by Agents

### Orchestrator Agent

- Reads KB files to understand project state
- Updates `tasks.md` with progress
- Ensures KB stays synchronized

### Codebase Analyst

- Writes findings to `research.md`
- Documents patterns and conventions
- Records validation commands

### Validator

- Logs test results to `validation.md`
- Records coverage and issues
- Documents fixes applied

## Workflows

### 1. Planning Phase (`/primer`)

- Seeds KB structure if missing
- Populates `research.md` with codebase analysis
- Updates `index.md` with context

### 2. Plan Creation (`/create-plan`)

- Adds PRP link to `index.md`
- Creates initial tasks in `tasks.md`
- Records decisions in `decisions.md`

### 3. Execution (`/execute-plan`)

- Updates task statuses in `tasks.md`
- Documents progress in task Notes
- Records validation in `validation.md`

## Best Practices

1. **Always timestamp entries** in research, decisions, and validation logs
2. **Keep tasks.md synchronized** - update status as work progresses
3. **Link between documents** - use anchors and references
4. **Maintain table format** in `tasks.md` for easy parsing
5. **Use consistent headings** for easy navigation

## Maintenance

- KB files should be committed to version control
- Review and update regularly during development
- Archive completed tasks periodically
- Keep validation logs for audit trail
