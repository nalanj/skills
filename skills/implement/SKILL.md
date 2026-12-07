---
name: implement
description: Use to implement a named GitHub issue as a pull request, in its own git worktree. Use when handed an issue number and asked to build it, pick up a ticket, or "implement #123".
---

# Implement

You are handed an issue number. The deliverable is **one open pull request** that does exactly what
that issue says, checks green, waiting on review. Do not merge it, and do not start on the next issue.

Read it first: `gh issue view <n> --json title,body,labels,assignees,comments`, plus every comment -
decisions usually live there, not in the body. Then read the code the issue points at, so you are
planning against the repo as it is now and not against whatever it was when the issue was written.
If the issue turns out to be bigger than one PR, or it describes work whose prerequisites are still
open, stop and say so - that is [feature-planning](../feature-planning/SKILL.md)'s job, not yours.

You understand it when you could state, in the issue's own words, what a user can do after this merges
and what is out of scope. If you cannot, that is a gap in the ticket, not in your reading: use
[understanding](../understanding/SKILL.md) to close it - one bare question per turn, tree in
`~/.cache/understanding/issue-<n>.md`, ask only what lives in their head, assume the rest. Anything you
clarify goes back into the issue body, so the ticket stays the record of the decision. Do not begin coding while a question that changes the shape of the work is still open;
a settled assumption about scope is worth more than an hour of code in the wrong direction.

Work in a worktree so the main checkout stays usable and abandoned attempts cost nothing:

```bash
git fetch origin
git worktree add ../<repo>-<issue-slug> -b feat/<issue-slug> origin/main
cd ../<repo>-<issue-slug>
```

Build it as the issue describes it, not as you would have written it: follow the conventions in the
surrounding code and any skill for that stack, keep commits small and reviewable, and run the
repo's build and tests as you go rather than once at the end. When the implementation disagrees with the issue, the issue loses, but say
so in the PR body; silent divergence is how a planned feature drifts.

Then open the PR with [creating-and-updating-prs](../creating-and-updating-prs/SKILL.md), which owns the
branch/push/`gh pr create`/check-watching mechanics. Link it with `Closes #<n>`, describe the
user-visible result rather than the diff, and note what you assumed. Watch the checks until green.
When review comes back, the worktree is still there: `gh pr comment` replies, push fixes to the same
branch, and `git worktree remove` only once the PR is merged.
