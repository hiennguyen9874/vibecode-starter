# Quick Start Guide

Get up and running with VibeCode Starter in 5 minutes.

## Prerequisites

- Claude AI (Sonnet 4.5) in Cursor or compatible IDE
- Basic understanding of your project's tech stack

## Step-by-Step Setup

### 1. Initialize the Knowledge Base

```bash
/primer
```

This will:

- ✅ Create the `kb/` directory structure
- ✅ Seed KB files with templates
- ✅ Analyze your existing codebase (if any)
- ✅ Record findings in `kb/research.md`

**Expected Output:**

- `kb/index.md` - Created
- `kb/tasks.md` - Created
- `kb/research.md` - Created
- `kb/decisions.md` - Created
- `kb/validation.md` - Created

### 2. Define Your Requirements

Edit `INITIAL.md` with your feature requirements:

```markdown
## FEATURE

- What you want to build
- User stories
- Success criteria

## EXAMPLES

- Input/output examples
- Use cases

## DOCUMENTATION

- Technical specs
- API definitions
- Data models

## OTHER CONSIDERATIONS

- Performance needs
- Security requirements
- Testing strategy
```

**Tip:** Use the template already in `INITIAL.md` as a starting point.

### 3. Create Implementation Plan

```bash
/create-plan INITIAL.md
```

This will:

- ✅ Research best practices (web + codebase)
- ✅ Design technical architecture
- ✅ Generate PRP in `PRPs/` directory
- ✅ Create tasks in `kb/tasks.md`
- ✅ Link PRP in `kb/index.md`

**Expected Output:**

- `PRPs/your-feature.md` - Comprehensive plan
- `kb/tasks.md` - Tasks added
- `kb/index.md` - PRP linked

### 4. Execute the Plan

```bash
/execute-plan PRPs/your-feature.md
```

This will:

- ✅ Implement features task by task
- ✅ Update status in `kb/tasks.md`
- ✅ Run validation gates (lint/type/test)
- ✅ Create tests automatically
- ✅ Log results in `kb/validation.md`

**Watch For:**

- Tasks moving: `todo` → `doing` → `review` → `done`
- Validation logs in `kb/validation.md`
- Only 1 task in `doing` at a time

## Quick Reference

### File Structure

```
.
├── kb/                    # Your project's brain
│   ├── index.md          # Start here for navigation
│   ├── tasks.md          # Task board
│   ├── research.md       # Patterns & findings
│   ├── decisions.md      # Why we chose X over Y
│   └── validation.md     # Test results
├── PRPs/                 # Implementation plans
├── INITIAL.md            # Your requirements
└── README.md             # Full documentation
```

### Command Cheat Sheet

| Command                | Purpose            | When to Use                     |
| ---------------------- | ------------------ | ------------------------------- |
| `/primer`              | Initialize project | First time, or new feature area |
| `/create-plan <file>`  | Generate plan      | After writing requirements      |
| `/execute-plan <file>` | Implement plan     | After reviewing the plan        |

### Knowledge Base Quick Checks

**Check Task Status:**

```bash
cat kb/tasks.md
```

**Review Latest Research:**

```bash
cat kb/research.md
```

**See Validation Results:**

```bash
cat kb/validation.md
```

**Review Decisions:**

```bash
cat kb/decisions.md
```

## Example Workflow

Let's build a user authentication feature:

### 1. Primer

```bash
/primer "Add user authentication with JWT"
```

### 2. Requirements (edit INITIAL.md)

```markdown
## FEATURE

- User registration with email/password
- Login with JWT token generation
- Password reset functionality

## EXAMPLES

POST /api/auth/register
{
"email": "user@example.com",
"password": "secure123"
}
→ Returns: { "user": {...}, "token": "..." }
```

### 3. Plan

```bash
/create-plan INITIAL.md
```

**Output:** `PRPs/user-authentication.md`

### 4. Execute

```bash
/execute-plan PRPs/user-authentication.md
```

### 5. Monitor Progress

Check `kb/tasks.md`:

```
| ID | Title | Status | Priority | Dependencies | Notes |
|----|-------|--------|----------|--------------|-------|
| 1  | Create User model | done | H | - | ✅ |
| 2  | Add auth endpoints | doing | H | 1 | In progress |
| 3  | Implement JWT | todo | H | 2 | |
| 4  | Add password reset | todo | M | 2 | |
| 5  | Write tests | todo | H | 3,4 | |
```

## Troubleshooting

### "KB files not found"

**Solution:** Run `/primer` to create them.

### "Tasks not updating"

**Solution:** Check `kb/tasks.md` is using correct table format.

### "Validation failing"

**Solution:** Check `kb/validation.md` for error details.

### "Plan too broad"

**Solution:** Break INITIAL.md into smaller, focused features.

## Understanding PRPs

PRPs (Project Requirement Plans) are context-rich implementation plans:

- **Template**: See `PRPs/TEMPLATE.md` for structure
- **Example**: Check `PRPs/example-user-authentication.md`
- **Generated**: Use `/create-plan` to auto-generate from INITIAL.md
- **Manual**: Copy template for custom PRPs

Key PRP features:

- Complete context (docs, gotchas, patterns)
- Validation loops (syntax → unit → integration → e2e)
- Step-by-step tasks with pseudocode
- Anti-patterns to avoid

## Next Steps

1. ✅ Run `/primer` to initialize
2. ✅ Fill out `INITIAL.md` with your feature
3. ✅ Run `/create-plan INITIAL.md` (uses PRP template)
4. ✅ Review the generated PRP
5. ✅ Run `/execute-plan PRPs/<feature>.md`
6. ✅ Monitor `kb/tasks.md` for progress
7. ✅ Review `kb/validation.md` for test results

## Pro Tips

1. **Start Small:** Begin with one focused feature
2. **Review PRPs:** Always review the plan before executing
3. **Watch Tasks:** Keep `kb/tasks.md` open to track progress
4. **Check Research:** Reference `kb/research.md` for patterns
5. **Record Decisions:** Update `kb/decisions.md` when making choices
6. **Validate Often:** Check `kb/validation.md` after each phase

## Need Help?

- 📖 Full docs: [README.md](./README.md)
- 📚 KB guide: [kb/README.md](./kb/README.md)
- 📋 PRP guide: [PRPs/README.md](./PRPs/README.md)
- 📝 Changelog: [CHANGELOG.md](./CHANGELOG.md)

---

**Ready to start?** Run `/primer` now! 🚀
