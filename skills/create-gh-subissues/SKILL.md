---
name: create-gh-subissues
description: Break a GitHub issue into smaller sub-issues and attach them as proper sub-issues using the GitHub sub-issue hierarchy. Use when the user says "create sub-issues", "split this into smaller issues", "break this up", "add sub-tasks", or wants to decompose a large ticket into a series of PRs. This skill uses the GitHub GraphQL API (not the REST API) to properly parent/child link issues.
---

# Create Sub-Issues

This skill breaks a GitHub issue into smaller, actionable sub-issues and properly attaches them as sub-issues via GitHub's sub-issue hierarchy.

## Prerequisites

### 1. Verify `gh` CLI is installed and authenticated

```bash
gh --version
gh auth status
```

If not authenticated, guide the user through `gh auth login`.

### 2. Understand the Issue

Start by reading the issue to understand what needs to be broken down:

```bash
gh issue view <ISSUE_NUMBER> --json title,body,labels,state --jq '.'
```

Or use the issue number the user provides.

## Step 1: Analyze the Issue

Read the issue body carefully and identify:

1. **Logical chunks** — separable units of work that could be a single PR
2. **Dependencies** — which chunks must come before others
3. **Current state** — what files/code are involved

### Where to Find Context

- Read the issue description thoroughly
- Look for step-by-step checklists or bullet points (these are often already-prepped sub-issues)
- Check related files mentioned in the issue to understand the scope
- Look for existing sub-issues that might already cover parts of the work

### Checking for Existing Sub-Issues

Before creating new sub-issues, check if the parent already has sub-issues:

```bash
gh api graphql -f query='
  query {
    repository(owner: "<OWNER>", name: "<REPO>") {
      issue(number: <PARENT_NUMBER>) {
        subIssues(first: 10) {
          nodes { number title }
        }
      }
    }
  }
' --jq '.data.repository.issue.subIssues.nodes'
```

Replace `<OWNER>`, `<REPO>`, and `<PARENT_NUMBER>` with the actual values.

If sub-issues already exist, ask the user if they want to:
- Add new ones in addition to existing
- Modify/replace existing ones
- Skip creating more (task is already decomposed)

## Step 2: Plan the Sub-Issues

Based on the analysis, create a plan. For each sub-issue, define:

1. **Title** — concise, action-oriented (e.g., "Add textInput helper to auth FuncMap")
2. **Body** — concrete steps with file paths and specific changes
3. **Labels** — appropriate labels for the repo (check existing labels with `gh label list --json name --jq '.[].name'`)

### Ordering Considerations

If chunks have dependencies, create them in the order they should be implemented. Add a note in each sub-issue's body indicating it depends on the previous one (or let the user know to set up issue dependencies via `gh issue edit --add-dependency`).

## Step 3: Create the Sub-Issues

Create each sub-issue with `gh issue create`. Use appropriate labels from the repo:

```bash
gh issue create \
  --title "<TITLE>" \
  --body "<BODY>" \
  --label "<LABEL>" \
  --label "<LABEL2>"
```

If no labels exist, omit the `--label` flag or ask the user what labels to use.

### Tip: Quote Strategy for Complex Bodies

For bodies with special characters, newlines, or code blocks, use a file:

```bash
cat > /tmp/issue-body.md << 'EOF'
Body content here...
EOF

gh issue create --title "Title" --body-file /tmp/issue-body.md
rm /tmp/issue-body.md
```

## Step 4: Attach Sub-Issues to Parent

**Important**: Creating an issue doesn't automatically make it a sub-issue. You must attach it using GitHub's GraphQL API.

### Get Node IDs

First, get the GraphQL node IDs for the parent issue and each sub-issue:

```bash
# Get parent issue node ID
gh api graphql -f query='
  query {
    repository(owner: "<OWNER>", name: "<REPO>") {
      issue(number: <PARENT_NUMBER>) { id }
    }
  }
' --jq '.data.repository.issue.id'
```

For each sub-issue, get their IDs (you can batch this):

```bash
gh api graphql -f query='
  query {
    r1: node(id: "<SUB_ISSUE_1_ID>") { ... on Issue { number id } }
    r2: node(id: "<SUB_ISSUE_2_ID>") { ... on Issue { number id } }
  }
'
```

### Attach with addSubIssue Mutation

Use the `addSubIssue` GraphQL mutation to attach each sub-issue to the parent:

```bash
gh api graphql -f query='
  mutation {
    addSubIssue(input: {
      issueId: "<PARENT_NODE_ID>",
      subIssueId: "<SUB_ISSUE_NODE_ID>"
    }) { clientMutationId }
  }
'
```

Do this for each sub-issue. Run them sequentially or in parallel (they're independent mutations).

## Step 5: Verify

Confirm the sub-issues are properly attached:

```bash
gh api graphql -f query='
  query {
    repository(owner: "<OWNER>", name: "<REPO>") {
      issue(number: <PARENT_NUMBER>) {
        subIssues(first: 10) {
          nodes { number title }
        }
      }
    }
  }
' --jq '.data.repository.issue.subIssues.nodes'
```

You should see all sub-issues listed under the parent.

## Step 6: Update Parent Issue (Usually Skip)

GitHub renders the sub-issue list on the parent automatically, so duplicating it in the body goes stale.
Only touch the parent body if it has an existing checklist or plan section that is now wrong - replace it
with a line pointing at the sub-issues rather than re-listing them:

```bash
gh issue edit <PARENT_NUMBER> --body "...planned as sub-issues, listed below..."
```

## Summary Checklist

- [ ] `gh` CLI installed and authenticated
- [ ] Analyzed the parent issue
- [ ] Checked for existing sub-issues
- [ ] Planned the sub-issue structure
- [ ] Created all sub-issues
- [ ] Got node IDs for parent and sub-issues
- [ ] Attached each sub-issue to parent via GraphQL
- [ ] Verified the hierarchy on the parent issue page

## Quick Reference

### Get Repository Info

```bash
gh repo view --json owner,name --jq '{owner: .owner.login, name: .name}'
```

### Check Available Labels

```bash
gh label list --json name --jq '.[].name'
```

### GraphQL Node ID Lookup (batch)

```bash
gh api graphql -f query='
  query {
    r<NUM>: repository(owner: "<OWNER>", name: "<REPO>") {
      issue(number: <NUM>) { number id }
    }
  }
'
```
