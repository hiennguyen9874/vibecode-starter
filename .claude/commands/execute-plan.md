---
description: Execute a development plan with file-based task management in kb/tasks.md
argument-hint: [plan-file-path]
---

# Execute Development Plan (KB-based Task Management)

## Critical Requirements

- **REQUIRED**: Maintain task board in `kb/tasks.md` throughout execution.
- Only **one** task in `doing` status at any time.

## Task Board Convention — `kb/tasks.md`

- Table columns: `ID | Title | Status | Priority | Assignee | Dependencies | Notes`
- **Status**: `todo` → `doing` → `review` → `done`
- Use Grep to find tasks by `^| ID |`, use search_replace to update Status/Notes.

## Step 1: Read and Parse the Plan

- Read `$ARGUMENTS` (PRPs/...md), list tasks, integration points, files.
- Verify all tasks exist in `kb/tasks.md`; if missing, **add** them (status `todo`).

## Step 2: Review Knowledge Base

- Read `kb/research.md` for relevant patterns and conventions.
- Check `kb/decisions.md` for architectural decisions affecting implementation.

## Step 3: Codebase Analysis

- Before coding:
  - Use Grep/Glob to locate where changes are needed and find similar patterns.
  - Read relevant files for context.

## Step 4: Implementation Loop (for each task)

1. Select first `todo` task → update Status to `doing` in `kb/tasks.md`.
2. Implement according to PRP & patterns from `kb/research.md`.
3. Update `Notes` column (files modified, commands run, quick results).
4. Run local lint/type/test.
5. When complete, update Status to `review`.

> Repeat for all tasks following dependency order.

## Step 5: Validation Phase

- Call **validator** with:
  - Description of "what was built"
  - List of changed files
  - Test commands from PRP
- Validator creates/runs tests.
- Record results in `kb/validation.md` (timestamp, pass/fail, coverage).
- Tasks meeting test criteria → update to `done`.
- Tasks lacking tests stay `review` + reason.

## Step 6: Final Report

- Summarize in PRP (append to end) **and** `kb/validation.md`:
  - Total tasks / done / review counts.
  - Issues encountered & resolutions.
  - Final commands to run lint/type/test.

## Step 7: Update Knowledge Base

- Ensure `kb/tasks.md` reflects final status.
- Document any new patterns discovered in `kb/research.md`.
- Record important decisions in `kb/decisions.md`.

---

# Execute BASE PRP

## PRP File: $ARGUMENTS

### Sequence:

1. Load PRP → understand full context.
2. ULTRATHINK → break down work, create specific todos in `kb/tasks.md`.
3. Implement code following PRP.
4. Run **validation gates** from PRP (lint/type/test).
5. Fix errors & rerun until passing.
6. Cross-check PRP checklist, finalize completion report.

> If validation fails: use error patterns from PRP to fix → rerun.
