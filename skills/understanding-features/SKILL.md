---
name: understanding-features
description: Use to turn a feature issue into a complete picture of the feature from the user's point of view. For scoping a feature request and rewriting an issue body.
---

# Understanding Features

The deliverable is the **issue itself**, rewritten in place with `gh issue edit <n> --body-file`
so that a reader who has never seen the code knows exactly what a user will experience: who it is
for, what they do, what they see, and what is deliberately missing. Not a plan, not a design doc.
Run the [understanding](../understanding/SKILL.md) method against it - decision tree in
`~/.cache/understanding/feature-<issue>.md`, one bare question per turn, prune/assume/contradict as
there - and when the tree is settled, transcribe it into the issue body and delete the cache file.

Every node you ask about must be a question about **experience**: which screen or entry point, what
triggers it, what the user sees on the way (empty, loading, error, partial), what they get on which
plan or role, what happens on a phone, what they are notified about and when, what "done" looks like
from their chair, and what they will notice is absent. A node is settled when someone could sketch
the screen from it, or when the user could say "yes, that's what I meant" without opening a file.
If answering a node requires knowing the schema, the endpoint, or which package owns it, the node is
about implementation - rewrite it as the user-visible consequence, or drop it.

Do not write technical detail into the issue. No file paths, no table or field names, no API routes,
no PR map, no library choices. This is the hardest part and the point of the skill: when they raise a
technical constraint, capture the *effect* ("only photos the user already uploaded, so nothing can
appear that they did not choose"), and leave the mechanism out. Existing technical content in the
body stays where it is, below your rewrite, under a heading they can move later - do not delete
work. Assumptions you made instead of asking still get listed, each with what it would cost to
reverse, because those are the ones that turn into surprises.

End with the body in this shape, in their words: what this is and who it is for; the experience,
walked through in the order a user meets it; what done means; what is out of scope with the reason it
was rejected; assumptions. Read it back once asking only *would a user recognize their own feature
here?* - if any paragraph could only be written by someone who knows the internals, the understanding
is not finished, so reopen the tree. Leave the issue open and linked to its parent or sub-issues;
this pass changes the description, never the scope of the ticket.
