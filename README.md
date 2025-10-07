# VibeCode Starter

AI-powered coding workflow using Claude agents with file-based Knowledge Base.

## Overview

This project provides a structured workflow for AI-assisted software development using:

- **3-Phase Planning → Implementation → Validation** workflow
- **File-based Knowledge Base** for project knowledge management
- **Specialized AI agents** for different development phases
- **Command-based workflow** for consistency and repeatability

## Complete Workflow

```
┌─────────────────────────────────────────────────────────────────────┐
│                        VIBECODE STARTER WORKFLOW                     │
└─────────────────────────────────────────────────────────────────────┘

   ┌─────────────────────────────────────────────────────────────┐
   │  STEP 0: Project Initialization (First Time Only)           │
   └─────────────────────────────────────────────────────────────┘
                                │
                                ▼
                         ┌─────────────┐
                         │  /primer    │  ← Initialize project
                         └─────────────┘    - Seed KB structure
                                │            - Analyze codebase
                                │            - Setup context
                                ▼
                    ┌──────────────────────┐
                    │   KB Created         │
                    │   - kb/index.md      │
                    │   - kb/tasks.md      │
                    │   - kb/research.md   │
                    │   - kb/decisions.md  │
                    │   - kb/validation.md │
                    └──────────────────────┘

   ┌─────────────────────────────────────────────────────────────┐
   │  STEP 1: Define Feature Requirements                        │
   └─────────────────────────────────────────────────────────────┘
                                │
                                ▼
                      ┌──────────────────┐
                      │  /init-feature   │  ← Create requirements
                      └──────────────────┘    - Guided prompts
                                │              - Examples & specs
                                │              - Success criteria
                                ▼
                       ┌─────────────────┐
                       │  INITIAL.md     │  Requirements Document
                       └─────────────────┘

   ┌─────────────────────────────────────────────────────────────┐
   │  STEP 2: Generate Implementation Plan                        │
   └─────────────────────────────────────────────────────────────┘
                                │
                                ▼
                    ┌──────────────────────┐
                    │  /create-plan        │  ← Generate PRP
                    │  INITIAL.md          │    - Research phase
                    └──────────────────────┘    - Task breakdown
                                │                - Technical design
                                ▼
              ┌──────────────────────────────────┐
              │  Outputs:                        │
              │  - PRPs/feature-name.md          │ Context-rich plan
              │  - kb/tasks.md (tasks created)   │ Task board updated
              │  - kb/index.md (PRP linked)      │ KB linked
              │  - kb/research.md (findings)     │ Research logged
              └──────────────────────────────────┘

   ┌─────────────────────────────────────────────────────────────┐
   │  STEP 3: Execute Implementation                              │
   └─────────────────────────────────────────────────────────────┘
                                │
                                ▼
                    ┌──────────────────────┐
                    │  /execute-plan       │  ← Implement feature
                    │  PRPs/feature.md     │    - Task-by-task
                    └──────────────────────┘    - Validation loops
                                │                - Test creation
                                │
                    ┌───────────┴───────────┐
                    ▼                       ▼
            ┌──────────────┐        ┌─────────────────┐
            │ Task Loop    │        │  Validation     │
            │              │        │                 │
            │ todo → doing │───────▶│  - Lint/Type   │
            │ doing → review│        │  - Unit Tests  │
            │ review → done│◀───────│  - Integration │
            └──────────────┘        └─────────────────┘
                    │
                    ▼
              ┌──────────────────────────────────┐
              │  Outputs:                        │
              │  - Code implementation           │ Feature built
              │  - kb/tasks.md (status updated)  │ Progress tracked
              │  - kb/validation.md (tests run)  │ Results logged
              │  - tests/ (test files created)   │ Tests written
              └──────────────────────────────────┘

   ┌─────────────────────────────────────────────────────────────┐
   │  CONTINUOUS: Monitor & Track                                 │
   └─────────────────────────────────────────────────────────────┘

        View Status              View Research           View Results
             │                         │                      │
             ▼                         ▼                      ▼
      ┌─────────────┐          ┌─────────────┐      ┌──────────────┐
      │ kb/tasks.md │          │kb/research  │      │kb/validation │
      │             │          │   .md       │      │    .md       │
      │ Task board  │          │             │      │              │
      │ with status │          │ Patterns &  │      │ Test results │
      └─────────────┘          │ findings    │      │ & coverage   │
                               └─────────────┘      └──────────────┘

═══════════════════════════════════════════════════════════════════

COMMAND QUICK REFERENCE:

  /primer              → Initialize project (first time only)
  /init-feature        → Create INITIAL.md requirements
  /create-plan FILE    → Generate implementation plan (PRP)
  /execute-plan FILE   → Implement the plan

FILES QUICK REFERENCE:

  INITIAL.md           → Feature requirements (what to build)
  PRPs/*.md            → Implementation plans (how to build)
  kb/tasks.md          → Task board (progress tracking)
  kb/research.md       → Codebase patterns (how things work)
  kb/decisions.md      → Architectural decisions (why we chose X)
  kb/validation.md     → Test results (what passed/failed)

═══════════════════════════════════════════════════════════════════
```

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

1. **`/primer`** - Initialize project and Knowledge Base (first time only)
2. **`/init-feature`** - Create INITIAL.md with guided prompts for feature requirements
3. **`/create-plan`** - Generate context-rich PRP from INITIAL.md
4. **`/execute-plan`** - Execute plan with task management and validation loops

### Knowledge Base (`kb/`)

File-based knowledge management system:

- **`index.md`** - Table of contents and overview
- **`tasks.md`** - Task board with status tracking
- **`research.md`** - Research findings and patterns
- **`decisions.md`** - Architectural Decision Records (ADR)
- **`validation.md`** - Test results and validation logs

See [`kb/README.md`](./kb/README.md) for detailed KB documentation.

## Workflow Details

### Step 0: Project Initialization (First Time Only)

```bash
/primer
```

**Purpose:** Set up project infrastructure

1. Creates KB structure (`kb/*.md` files)
2. Analyzes existing codebase patterns
3. Records findings in `kb/research.md`
4. Sets up context engineering

**Run once per project** or when starting new feature area

---

### Step 1: Define Feature Requirements

```bash
/init-feature "Feature description"
```

**Purpose:** Create comprehensive requirements document

1. Guides through requirements gathering
2. Asks about objectives, examples, technical specs
3. Generates structured `INITIAL.md`
4. Ensures complete specification

**Output:** `INITIAL.md` with feature requirements

---

### Step 2: Generate Implementation Plan

```bash
/create-plan INITIAL.md
```

**Purpose:** Create context-rich PRP (Project Requirement Plan)

1. Reads requirements from `INITIAL.md`
2. Conducts research (web + codebase)
3. Designs technical architecture
4. Breaks down into ordered tasks
5. Creates PRP in `PRPs/` directory
6. Initializes tasks in `kb/tasks.md`

**Output:**

- `PRPs/feature-name.md` (implementation plan)
- Tasks in `kb/tasks.md`
- PRP linked in `kb/index.md`

---

### Step 3: Execute Implementation

```bash
/execute-plan PRPs/feature-name.md
```

**Purpose:** Implement feature with validation

1. Parses plan and loads tasks
2. Implements task-by-task
3. Runs validation loops (lint → test → integration)
4. Creates tests automatically
5. Updates `kb/tasks.md` status
6. Logs results in `kb/validation.md`

**Output:**

- Code implementation
- Test files
- Updated KB with progress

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

### Quick Start (4 Commands)

1. **Initialize your project** (first time only):

   ```bash
   /primer
   ```

   This creates the KB structure and analyzes your codebase.

2. **Define your feature requirements:**

   ```bash
   /init-feature "Brief feature description"
   ```

   Answer guided prompts to create comprehensive `INITIAL.md`.

3. **Generate implementation plan:**

   ```bash
   /create-plan INITIAL.md
   ```

   Creates context-rich PRP with research, tasks, and validation gates.

4. **Execute the plan:**

   ```bash
   /execute-plan PRPs/[feature-name].md
   ```

   Implements feature task-by-task with automatic testing and validation.

### Alternative: Manual INITIAL.md

If you prefer to write `INITIAL.md` manually:

1. Copy the template structure from existing `INITIAL.md`
2. Fill in all sections (FEATURE, EXAMPLES, DOCUMENTATION, OTHER CONSIDERATIONS)
3. Then run `/create-plan INITIAL.md`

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
│       ├── init-feature.md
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
