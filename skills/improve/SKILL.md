---
name: improve
description: Use this skill when you're asked to plan an improvement
---

# Improve

This skill will help you work through an improvement with an engineer. It defines the following files with a specific structure:

- ~/improvements/{org}/{repo}
  - {improvement-slug}-{status}/
    - IMPROVEMENT.md
    - LOG.md
    - tasks/
      - 1-{task-slug}-{status}.md
      - 2-{task-slug}-{status}.md
      - ...
      
## Where to put the files

Put them in `~/improvements/{org}/{repo}`.

## Improvement Slug

The improvement slug should be `kebab-case`.

## Improvement Status

Improvements can have a status of `plan`, `ready`, `build`, or `done`.

## IMPROVEMENT.md

The `IMPROVEMENT.md` file should be a description of a software improvement, from a user's perspective. It should describe why users want the improvement, how they will use it, and how we intend to build it.

## LOG.md

The LOG.md file is an important element for agents to coordinate as they work. It's an append-only markdown file log of what has been changed in the improvement. Any updates to the improvement, like file edits, status changes, or new tasks, should be noted in LOG.md.

## Task Files

Task files define a specific set of changes to the code to help achieve the improvement. Taks files should define sets of changes that, when completed, improve the code but keep it running without error when applied.

Tasks should target under 500 lines of code changes so that each task completion can be easily reviewed by a human. It's reasonable to go beyond that 500 line target if there's no way to provide a meaningful change without exceeding that number of lines.

The 500 lines is a guideline. It's an estimate. Don't worry about small margins around it or about planning in such high detail that every line of code is in the task. You just want a sense of what changes are needed and their general order of magnitude.

Task files should include a specific description of the planned changes. Tasks should be designed to minimize risk for rolling out the change.

Each task file should also end with a set of completion criteria for the task. Completion criteria should include noting that the full repository lint and test sets have been run, if they're present.

It's OK to note that some completion criteria need to be completed by a human. Most tasks will include "Human: Code review" as a completion critera.

When a migration is built, it should almost always be a free-standing task and not combined with other work. It's almost always safer to ship migrations on their own than combined with code depending on the migration.

## Task Ordering

Tasks should be ordered so that dependent steps follow the steps they depend on. Migrations are almost always going to happen first in a list of tasks, before any code that depends on them. If task B requires something from task A, task A should be listed first. 
