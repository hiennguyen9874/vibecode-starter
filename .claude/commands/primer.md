---
description: Initialize Vibe Planning + Context Engineering for project (new or existing). Seeds file-based Knowledge Base structure.
argument-hint: [optional: brief objective/context or path to INITIAL.md]
---

# /primer — Vibe Planning & Context Engineering (KB-based)

## Objectives

- Unstructured exploration: ideas, architecture, tech stack.
- For existing projects: understand codebase using **codebase-analyst**.
- Prepare Context Engineering: Knowledge Base, Task Management, Memory, Prompt rules.

## Process

### Step 0 — Seed KB if Missing

- If not present, **create**:
  - `kb/index.md`
  - `kb/tasks.md`
  - `kb/research.md`
  - `kb/decisions.md`
  - `kb/validation.md`
- Add "Created by /primer [timestamp]" at the top of each file.

### Step 1 — Read & Setup

- If `$ARGUMENTS` is a path: read to understand objectives.
- Read `CLAUDE.md`, `README.md`, `examples/` (if present).
- Create/complete `INITIAL.md` if missing (use standard PRD template).

### Step 2 — Codebase Analysis

- Call **codebase-analyst** to gather:
  - Architecture, conventions, patterns.
  - Test framework & validation commands.
  - Similar implementations (specific paths).
- Record **findings** in `kb/research.md` with heading & timestamp.
- Update `kb/index.md` section "Latest Research" (insert anchor).

### Step 3 — Context Engineering Setup

- Record "Context Components" section in `kb/index.md`:
  - **Knowledge Base**: file-based in `kb/`
  - **Task Management**: `kb/tasks.md`
  - **Memory Systems**: summary from `CLAUDE.md`
  - **Prompt Engineering**: link to rules/highlights
- List external documentation (use WebSearch when needed) in `kb/research.md`.

### Step 4 — Create/Update INITIAL.md (PRD)

- Write/refine `INITIAL.md` with sections:
  - FEATURE / EXAMPLES / DOCUMENTATION / OTHER CONSIDERATIONS
  - Integration points, performance requirements, success criteria.

### Output

- `INITIAL.md` exists and is updated.
- `kb/*` files are seeded/populated.
- Context components checklist in `kb/index.md`.
- Documentation catalog & reference links (if WebSearch used).
