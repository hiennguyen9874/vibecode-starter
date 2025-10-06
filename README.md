# VibeCode Starter

AI-powered coding workflow using Claude agents with file-based Knowledge Base.

## Overview

This project provides a structured workflow for AI-assisted software development using:

- **3-Phase Planning → Implementation → Validation** workflow
- **File-based Knowledge Base** for project knowledge management
- **Specialized AI agents** for different development phases
- **Command-based workflow** for consistency and repeatability

## Architecture

### Agents (`.claude/agents/`)

1. **Orchestrator** (`orchestrator.md`)

   - Coordinates the complete 3-phase workflow
   - Manages KB and delegates to sub-agents
   - Ensures consistency and completeness

2. **Codebase Analyst** (`codebase-analyst.md`)

   - Analyzes project structure and patterns
   - Extracts conventions and best practices
   - Records findings in `kb/research.md`

3. **Validator** (`validator.md`)
   - Creates and runs tests
   - Validates functionality
   - Logs results in `kb/validation.md`

### Commands (`.claude/commands/`)

1. **`/primer`** - Initialize planning and context engineering
2. **`/create-plan`** - Generate implementation plan from requirements
3. **`/execute-plan`** - Execute plan with task management

### Knowledge Base (`kb/`)

File-based knowledge management system:

- **`index.md`** - Table of contents and overview
- **`tasks.md`** - Task board with status tracking
- **`research.md`** - Research findings and patterns
- **`decisions.md`** - Architectural Decision Records (ADR)
- **`validation.md`** - Test results and validation logs

See [`kb/README.md`](./kb/README.md) for detailed KB documentation.

## Workflow

### Phase 1: Planning

```bash
/primer [optional: INITIAL.md or objective]
```

1. Seeds KB structure if missing
2. Analyzes codebase with `codebase-analyst`
3. Records findings in `kb/research.md`
4. Prepares context engineering components

### Phase 2: Create Plan

```bash
/create-plan [requirements-file-path]
```

1. Analyzes requirements
2. Conducts research (web + codebase)
3. Designs technical architecture
4. Creates PRP in `PRPs/` directory
5. Initializes tasks in `kb/tasks.md`

### Phase 3: Execute Plan

```bash
/execute-plan [plan-file-path]
```

1. Parses plan and verifies tasks
2. Implements features following task board
3. Updates task status progressively
4. Validates with tests
5. Records results in KB

## Key Features

### File-Based Knowledge Base

- **Version controlled** - All knowledge in Git
- **Human readable** - Markdown format
- **No external dependencies** - Works offline
- **Easily searchable** - Standard text tools

### Task Management

Tasks tracked in `kb/tasks.md` with:

- Unique IDs
- Status tracking (todo → doing → review → done)
- Priority and dependencies
- Progress notes

Only 1 task in `doing` status at a time for focused work.

### Research & Patterns

`kb/research.md` contains:

- Codebase patterns and conventions
- Similar implementations
- Testing strategies
- Validation commands

### Decision Tracking

`kb/decisions.md` records:

- Architectural decisions (ADR)
- Context and rationale
- Alternatives considered
- Consequences

### Validation Logs

`kb/validation.md` tracks:

- Test execution results
- Coverage reports
- Issues and fixes
- Timestamped sessions

## Getting Started

1. **Initialize your project:**

   ```bash
   /primer
   ```

2. **Create a requirements document:**

   - Create `INITIAL.md` with feature requirements
   - Or provide objectives directly to `/primer`

3. **Generate implementation plan:**

   ```bash
   /create-plan INITIAL.md
   ```

4. **Execute the plan:**
   ```bash
   /execute-plan PRPs/[feature-name].md
   ```

## Project Structure

```
.
├── .claude/
│   ├── agents/              # AI agent definitions
│   │   ├── orchestrator.md
│   │   ├── codebase-analyst.md
│   │   └── validator.md
│   └── commands/            # Workflow commands
│       ├── primer.md
│       ├── create-plan.md
│       └── execute-plan.md
├── kb/                      # Knowledge Base
│   ├── README.md
│   ├── index.md
│   ├── tasks.md
│   ├── research.md
│   ├── decisions.md
│   └── validation.md
├── PRPs/                    # Project Requirement Plans
│   ├── README.md
│   ├── TEMPLATE.md          # PRP template (context-rich)
│   └── example-*.md         # Example PRPs
├── INITIAL.md              # PRD template
├── QUICKSTART.md           # Quick start guide
└── README.md               # This file
```

## Migration from Archon

This version uses a **file-based Knowledge Base** instead of Archon MCP:

- ✅ No external service dependencies
- ✅ Full version control integration
- ✅ Human-readable markdown format
- ✅ Offline capability
- ✅ Easy to backup and migrate

All task management, research, and validation logging is now handled through markdown files in the `kb/` directory.

## Best Practices

1. **Always run `/primer` first** for new projects or features
2. **Keep KB files synchronized** with actual progress
3. **One task in `doing` status** at a time
4. **Record decisions** as they are made
5. **Update validation logs** after each test run
6. **Link PRPs** in `kb/index.md` for easy reference

## Contributing

When extending this workflow:

1. Document patterns in `kb/research.md`
2. Record architectural decisions in `kb/decisions.md`
3. Update agent definitions if behavior changes
4. Add command documentation for new workflows

## License

[Your License Here]
