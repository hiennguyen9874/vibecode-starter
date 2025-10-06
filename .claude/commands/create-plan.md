---
description: Create a comprehensive implementation plan from requirements document through extensive research. Records tasks in kb/tasks.md and links in kb/index.md
argument-hint: [requirements-file-path]
---

# Create Implementation Plan from Requirements (KB-based)

## Step 1: Read and Analyze Requirements

- Read `$ARGUMENTS` (INITIAL.md/feature doc).
- Extract: objectives, technical constraints, success criteria, integration needs, perf/scalability requirements.

## Step 2: Research Phase

### 2.1 Web Research (when needed)

- Best practices, documentation, case studies, libraries/tools.
- Record findings in `kb/research.md` with timestamp.

### 2.2 Knowledge Base Review

- Read existing `kb/research.md` for relevant patterns.
- Check `kb/decisions.md` for architectural decisions that may impact this feature.

### 2.3 Codebase Analysis

- **REQUIRED** call `codebase-analyst` to get conventions, patterns, test commands, similar implementations.
- Results automatically recorded in `kb/research.md`.

## Step 3: Planning & Design

- **Task Breakdown**: with IDs, priorities, dependencies, reasonable size.
- **Technical Architecture**: components, data flow, API, DB schema (if applicable), integration points.
- **Implementation References**: files to modify/create, doc links, code examples, additional libraries.
- **Testing Strategy**: test types, coverage goals, validation commands.

## Step 4: Write Plan → `PRPs/[feature-name].md`

Follow this skeleton:

- Overview, Requirements Summary
- Research Findings (Best Practices / References / Decisions)
- Implementation Tasks (with IDs matching kb/tasks.md)
- Integration Points (Files to modify/create)
- Technical Design (ASCII diagram if needed)
- Dependencies/Libraries
- Testing Strategy
- Success Criteria
- Validation Gates (lint/type/test commands)
- Notes

## Step 5: Update Knowledge Base

- Add PRP link to `kb/index.md` under "PRPs" section with 3–7 line summary.
- Create initial tasks in `kb/tasks.md` (Status=`todo`, with IDs matching PRP).
- Record any architectural decisions in `kb/decisions.md`.

## Step 6: Plan Validation

- Ensure complete coverage of requirements, correct sequence, clear integration points, research-backed, actionable.

## Output

- Saved `PRPs/[feature-name].md`
- `kb/index.md` has PRP link and summary
- `kb/tasks.md` has corresponding task rows
- Print: `You can now execute this plan using: /execute-plan PRPs/[feature-name].md`
