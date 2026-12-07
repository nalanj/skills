---
name: feature-planning
description: Use to split a fully-specified feature issue into a sequence of sub-issues, each one a shippable pull request. For turning a finished feature description into an ordered delivery plan.
---

# Feature Planning

Input is a parent issue that already describes the feature completely from the user's point of view -
if it does not, use [understanding-features](../understanding-features/SKILL.md) on it first. Output is
that issue's sub-issue list: an ordered sequence where **one sub-issue becomes one shippable pull
request**, and merging them in order lands the whole feature. Do the splitting with
[create-gh-subissues](../create-gh-subissues/SKILL.md), which owns the GraphQL attaching and the
blocked-by chain. Your job ends when the sub-issues exist - no branches, no code, no pull requests;
someone else drives the plan from here.

Size each step at roughly **4-8 files and ~400 lines changed**. That is a target, not a rule: go over
when a slice genuinely cannot be cut smaller without leaving main broken, and split anything much
larger than that. Prefer vertical slices - a step a user could see working - over horizontal layers
("the model", "the handlers", "the tests"), and put the first dogfoodable slice early so the rest can
be judged against something real. A step that ships nothing visible is fine when it unblocks one, but its
body must say why it stands alone - what makes it a separate deploy, not just a separate diff.

**A migration is always its own issue, whenever it can be.** Schema changes are risky precisely because
application state has to be correct both before and after they run, so the deploy that changes the table
must not also change the code that reads it. Backward-compatible column/table additions first, code that
uses them next, destructive cleanup last, each in its own step. A migration rides along with feature code
only when separating them would leave main genuinely broken - and then the issue says why.

Plan the steps by reading the code, not by asking: the repo tells you file counts, existing patterns, and
what each slice touches, so size estimates come from that. Ask about what only they know - ordering
tradeoffs, what must ship first, appetite for risk, whether a slice is worth it at all - using the
[understanding](../understanding/SKILL.md) method (decision tree in `~/.cache/understanding/plan-<issue>.md`,
one bare question per turn, prune and assume freely). Plans are complicated enough that a few turns of this
is normal; settle the order before creating anything, and delete the cache file when the plan is agreed.

Each sub-issue body states: the user-visible result once this step merges, the files it will likely touch,
and which issue blocks it. The last step is the release: removing the flag or allowlist that hid the feature,
and it is the one that closes the parent. Do not restate the sequence in the parent's body - GitHub renders
its sub-issue list for you, and a duplicated plan out of sync with the real one is worse than none.
