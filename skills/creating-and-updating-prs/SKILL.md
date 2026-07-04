---
name: creating-and-updating-prs
description: How to create and update pull requests with GitHub. Use when creating PRs, pushing changes, or monitoring PR checks.
---

# PRs

When creating a PR:

1. Make sure you're on the `main` branch and that it's up to date with the origin.
2. Create a branch other than `main`. PRs can't be created on the `main` branch.
3. Use `gh` cli to create the actual pull request.
4. Once the PR is created be sure to watch the PR checks with gh cli and ensure they're successful. If not, review the logs for the checks and resolve the errors.
5. After making subsequent changes to the branch, make sure to push them and resolve any check errors.

## gh cli

### Create a PR

```bash
# From a fresh branch (creates branch and pushes in one step)
gh pr create --base <base-branch> --title "<title>" --body-file /tmp/body.md

# If branch already exists and is pushed
gh pr create --base main --head <branch-name> --title "<title>" --body-file /tmp/body.md
```

**Notes:**
- PR bodies support markdown formatting
- If the PR resolves an issue, include `Closes #<issue-number>` in the body
- If no body is needed, use `"-"` as the body

**Common flags:**
- `--base` — Target branch (usually `main`)
- `--head` — Your branch name (required when branch exists on remote)
- `--title` — PR title (Conventional Commits format recommended)
- `--body` — PR description (supports markdown)

### Watch Checks

```bash
# List all checks for the current PR
gh pr checks

# Watch checks in real-time (re-runs every 30s)
gh pr watch

# View detailed logs for a failed check
gh run view <run-id> --log

# List recent workflow runs
gh run list --limit 10
```
