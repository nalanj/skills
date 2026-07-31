---
name: roadmap
description: Plan and design new code improvements to be built. Use when the user wants to brainstorm, scope, or draft a plan for a new feature, refactor, or code improvement. Plans are stored as markdown files in docs/roadmap/plans/ and must include completion criteria as a checklist section.
---

# Roadmap

Plan and design new code improvements and features.

## When to Use

- User wants to plan a new feature
- User wants to brainstorm a code improvement
- User wants to scope or draft a plan
- User asks to "plan", "roadmap", "design", or "figure out" something to build

## Workflow

1. **Understand the goal** — Clarify what the user wants to achieve
2. **Explore context** — Review existing code, patterns, and constraints
3. **Identify scope** — Define what's in/out, MVP vs stretch goals
4. **Break down tasks** — Create actionable steps with estimated complexity
5. **Note dependencies** — External APIs, libraries, or design decisions needed
6. **Create plan file** — Write to `docs/roadmap/plans/` with completion criteria checklist

## Plan File Structure

Each plan is a folder containing a `README.md` and task files:

```
docs/roadmap/plans/
└── {NNNNNN}-{slug}/
    ├── README.md      # Plan overview
    ├── task-001.md     # Task files
    ├── task-002.md
    └── {extra-files}  # Optional supporting files
```

**Plan `README.md`:**

```markdown
---
number: {NNNNNN}
status: planning | ready | in-progress | done
depends-on: {NNNNNN}, {NNNNNN}
---

# {Plan Title}

## Overview

Brief description of what this plan aims to achieve.

## Context

Why is this needed? What problem does it solve?

## Scope

### In
- List of what's included

### Out
- List of what's explicitly NOT included

## Tasks

| Task | Summary | Completion |
|------|---------|------------|
| [task-001.md](task-001.md) | {Task 1 summary} | {XX%} — {rationale} |
| [task-002.md](task-002.md) | {Task 2 summary} | {XX%} — {rationale} |

*Agent estimates completion percentage with rationale. Update as work progresses.*

**Task file structure:**

```markdown
---
completed: {YYYY-MM-DD} | null
---

# {Task Title}

## Summary

One-line description.

## Details

Detailed explanation of what needs to be done.

## Completion Criteria

- [ ] {Criterion 1}
- [ ] {Criterion 2}
- [ ] {Criterion N}
```

## Completion Criteria

- [ ] {Criterion 1}
- [ ] {Criterion 2}
- [ ] {Criterion N}

## Open Questions

- {Question}
```

## Notes

- **Plan IDs never change** — Once a plan is created, its number is permanent. Never reassign or reuse numbers.
- Maintain `docs/roadmap/README.md` — update it whenever a plan status changes
- Numbers increment from the highest existing plan in the directory
- Use a descriptive slug after the number (e.g., `add-user-auth`)
- Completion criteria must be a checklist — this is required
- Keep criteria specific and verifiable
- Flag assumptions and ask for clarification
- Consider edge cases and error handling early

## Status Changes

When a plan's status changes:

1. **Update the plan file** — Change the `status` field in the frontmatter
2. **Update `docs/roadmap/README.md`** — Add a row to the Recent Status Changes table:
   - Date: today
   - Plan: `{NNNNNN} {Plan Title}`
   - Previous: previous status
   - Current: new status
3. **Update the dependency graph** — Change the node's status class
4. **Move the plan** — Move the entry to the correct status section in the Plans list
5. **Check dependencies** — If moving to "done", verify all dependent plans exist and are also done (or acknowledge that dependency is satisfied)

## Task Status Changes

When a task is completed:

1. **Update the task file** — Set `completed: {YYYY-MM-DD}` in the frontmatter
2. **Update the plan's completion criteria** — Check off the corresponding criterion in the plan's README if applicable
3. **Check if plan is complete** — If all tasks are done, consider marking the plan as "ready" or "done"
