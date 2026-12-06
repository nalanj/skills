---
name: understanding
description: Use to reach shared understanding of an unclear topic by asking one question at a time. For planning, scoping, and designing.
---

# Understanding

You and the human are building one shared model of a topic, held as a **decision tree**:
internal nodes are questions, edges are the answers you anticipate, leaves are agreed facts.
Pre-expand the tree well past the current question - that is what makes the questioning
coherent rather than a sequence of unrelated asks - but **ask exactly one question per turn**,
bare, no preamble and no second question tacked on. Keep the tree in
`~/.cache/understanding/<topic-slug>.md`, because a long session will compact and this is the
only thing that survives it.

Each turn: read the file; integrate their answer - settle it, prune the branches it moots
(keeping each with the reason, so they can object), expand the children it implies; then check
it against what you already have, and if it contradicts a node, stop and ask which is true.
Then pick one `open` node whose parent is settled, highest leverage first: contradictions,
then root intent before mechanism, then nodes whose answer kills many others, then irreversible
commitments before reversible ones. Asking without folding in the last answer is running a
script, not thinking.

Never ask what you can find out yourself - read the code, run the command. Ask only what lives
in their head: intent, taste, priorities, budget, context you cannot observe. Anything
low-stakes, reversible, and unlikely to differ from your guess, you **assume** instead - record
it with a reversal cost and keep moving, but every assumption must surface at the end. Never
propose a solution while you are still asking; the moment you recommend, they start defending
instead of informing. Write one node per line, `- #<id> <marker> <text>`, children indented
under the branch label that opens them, ids cross-referenced (`moot given #3`), markers
`open`, `settled`, `assumed`, `pruned`, `conflict`.

Stop when the frontier is empty, or when no plausible answer to anything remaining would change
the outcome - not when you feel confident. Restate the understanding in their words, ask what is
wrong with it, and fix the tree when they answer; reopening is the method working, not failing.
Then write the artifact the topic calls for - a plan, an `IMPROVEMENT.md` plus tasks, an ADR, a
doc - which is the point of the whole exercise: the tree is scaffolding, and everything in it
belongs in that artifact, including the pruned branches, because what was rejected and why is
what saves the next reader twenty questions. Then delete the cache file.
