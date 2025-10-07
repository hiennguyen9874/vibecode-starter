# Changelog

All notable changes to this project will be documented in this file.

## [2.0.0] - 2025-10-06

### 🚀 Major Changes

#### Migration to File-Based Knowledge Base

**Removed:**

- Archon MCP dependency for task management
- External service dependencies
- `mcp__archon__*` function calls

**Added:**

- File-based Knowledge Base in `kb/` directory
- Markdown-based task management in `kb/tasks.md`
- Research log in `kb/research.md`
- Architectural Decision Records in `kb/decisions.md`
- Validation logs in `kb/validation.md`
- KB index and navigation in `kb/index.md`

### 📝 Updated Agent Definitions

#### Orchestrator (`orchestrator.md`)

- ✅ Now manages KB files instead of Archon
- ✅ Updated workflow to maintain `kb/tasks.md`
- ✅ Records progress in KB files
- ✅ All content translated to English

#### Codebase Analyst (`codebase-analyst.md`)

- ✅ Writes findings to `kb/research.md`
- ✅ Includes timestamp and anchors for navigation
- ✅ All content translated to English

#### Validator (`validator.md`)

- ✅ Logs test results to `kb/validation.md`
- ✅ Records coverage and issues with timestamps
- ✅ Added JavaScript/TypeScript test templates
- ✅ All content translated to English

### 🔧 Updated Commands

#### `/primer` (`primer.md`)

- ✅ Seeds KB structure if missing
- ✅ Creates all KB files with templates
- ✅ Records initial research in KB
- ✅ All content translated to English

#### `/init-feature` (`init-feature.md`) - **NEW**

- ✅ Guided prompts for creating INITIAL.md
- ✅ Interactive mode for requirements gathering
- ✅ Quick mode with feature description argument
- ✅ Validates completeness before finalizing
- ✅ Alternative to manual INITIAL.md creation

#### `/create-plan` (`create-plan.md`)

- ✅ Creates tasks in `kb/tasks.md`
- ✅ Links PRP in `kb/index.md`
- ✅ Records decisions in `kb/decisions.md`
- ✅ All content translated to English

#### `/execute-plan` (`execute-plan.md`)

- ✅ Updates task status in `kb/tasks.md`
- ✅ Logs validation in `kb/validation.md`
- ✅ Documents progress in KB
- ✅ All content translated to English

### 📚 New Documentation

**Created:**

- `README.md` - Project overview and workflow guide
- `QUICKSTART.md` - 5-minute quick start guide
- `INITIAL.md` - PRD template for requirements
- `kb/README.md` - Knowledge Base documentation
- `kb/index.md` - KB table of contents
- `kb/tasks.md` - Task board template
- `kb/research.md` - Research log template
- `kb/decisions.md` - ADR template with examples
- `kb/validation.md` - Validation log template
- `PRPs/README.md` - PRP structure and usage guide
- `PRPs/TEMPLATE.md` - Context-rich PRP template (v2)
- `PRPs/example-user-authentication.md` - Complete PRP example
- `CHANGELOG.md` - This file

### 📋 PRP Template v2 Features

**Context-Rich Implementation Plans:**

- ✅ **All Needed Context** section with documentation URLs, file paths, gotchas
- ✅ **Current/Desired Codebase Tree** for structural clarity
- ✅ **Data Models First** approach for type safety
- ✅ **Task-by-Task YAML** format with clear ordering
- ✅ **Per-Task Pseudocode** with CRITICAL implementation details
- ✅ **4-Level Validation Loop**: Syntax → Unit → Integration → E2E
- ✅ **Integration Points** for DB, config, routes, dependencies
- ✅ **Anti-Patterns Section** to avoid common mistakes
- ✅ **Security & Performance** considerations built-in
- ✅ **Living Document** approach with status tracking

### 🔄 Workflow Improvements

**Complete 4-Step Workflow:**

1. **`/primer`** - Project initialization (KB structure, codebase analysis)
2. **`/init-feature`** - Requirements creation (guided prompts for INITIAL.md)
3. **`/create-plan`** - Plan generation (context-rich PRP with tasks)
4. **`/execute-plan`** - Implementation (task-by-task with validation)

**Visual Workflow Diagram:**

- ✅ ASCII art workflow diagram in README
- ✅ Shows all steps from initialization to completion
- ✅ Illustrates KB file interactions
- ✅ Command quick reference included

**Improved Documentation:**

- ✅ Each step clearly explained with purpose and output
- ✅ Alternative manual workflow documented
- ✅ Example workflow with real feature (JWT auth)
- ✅ Quick start guide updated with new command

### 🌍 Internationalization

- ✅ All agent definitions translated to English
- ✅ All command definitions translated to English
- ✅ All KB templates in English
- ✅ All documentation in English
- ✅ Maintained Vietnamese workflow concepts (PRP, etc.)

### 🎯 Benefits of Migration

1. **No External Dependencies**

   - Works completely offline
   - No service outages or API limits
   - Faster execution

2. **Version Control Integration**

   - Full Git integration
   - Easy to diff and merge
   - Complete audit trail

3. **Human-Readable Format**

   - Markdown files easy to read and edit
   - Standard text tools work
   - Accessible to all team members

4. **Portability**

   - Easy to backup and restore
   - Simple to migrate between projects
   - No vendor lock-in

5. **Simplicity**
   - Clear file structure
   - Easy to understand and maintain
   - Reduced complexity

### 🔄 Migration Guide

If migrating from Archon-based version:

1. Run `/primer` to seed KB structure
2. Manually migrate existing tasks to `kb/tasks.md`
3. Copy research notes to `kb/research.md`
4. Record decisions in `kb/decisions.md`
5. Update PRPs to reference KB instead of Archon

### 📦 Project Structure

```
vibecode-starter/
├── .claude/
│   ├── agents/           # AI agent definitions
│   └── commands/         # Workflow commands
├── kb/                   # Knowledge Base
│   ├── index.md
│   ├── tasks.md
│   ├── research.md
│   ├── decisions.md
│   └── validation.md
├── PRPs/                 # Project Requirement Plans
├── INITIAL.md           # Requirements template
├── README.md            # Project documentation
└── CHANGELOG.md         # This file
```

### 🚧 Breaking Changes

- **Archon MCP calls removed** - No longer compatible with Archon-based workflows
- **Task management format changed** - Tasks now in markdown table format
- **File paths changed** - KB files in new locations

### ⚡ Performance Improvements

- Faster execution (no external API calls)
- Immediate status updates
- No network latency

### 🐛 Bug Fixes

- N/A (initial KB-based release)

---

## [1.0.0] - Previous

### Initial Archon-Based Implementation

- Orchestrator agent with Archon integration
- Codebase analyst
- Validator agent
- Planning workflow commands
- Vietnamese documentation

---

_For full documentation, see [README.md](./README.md)_
