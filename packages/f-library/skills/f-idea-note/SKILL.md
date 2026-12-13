---
name: f-idea-note
description: >-
  Write or extend an idea note in the f_ library's ideas/ folder: the first written home of a research thread, before any spec. Use
  whenever asked to "write an ideas/ note", "capture this in ideas/", "add this to the ideas file",
  "write up an idea note that answers this question", or to record a conversation, survey, comparison
  or what-if about something not yet decided or built. Also use when a chat has turned into research
  and the user wants it kept. Not for specs, plans or task lists (specify-workflow and the others),
  and not for reference docs about something already built.
---

# Idea notes

An idea note holds a research thread while it is still open: a question and what we found, or a
conversation and where it got to. It is loose on purpose. It does not commit anyone to building
anything.

Notes live in `ideas/`. Check for an existing note on the same thread and extend that one.

Before writing, read `docs/max-reference/jit_fx.md` and `jit_fx_vs_ideas.md`, then
`docs/f-reference/module-inventory.md`. Say what overlaps, or that nothing does, and update a grade
in `jit_fx_vs_ideas.md` if the check changes it. Scan the tripwires in `.specify/gates.md` and say
which gate the idea touches, if any. Leave modules in `.specify/paused/` out of the analysis.

## Start early, and record sources as you read

Open the note as soon as there is something to keep, not at the end. **Add a source line when you
open the source, before using anything from it.** Skimming and studying are not different for you:
whatever you load, you can reproduce in detail, so there is no point at which a source starts to
count. What matters is what you carry forward.

- Write findings in your own words: what it does and why it works.
- Do not copy a source's constants, structure or code into the note. If one is worth keeping, mark
  it at that spot as taken from that source.
- If you recall a technique without opening anything, list it as from model memory, not checked.
- If a subagent or a fetch tool read it, say so: what reached you was a summary.
- If the thread began in chat, list the sources from earlier in the conversation, and say which you
  can no longer pin down.

## Shape

```markdown
# <Name or question>

_Status: <concept | research | open question | decided | superseded>. <Date>, <who>: why this came up.
What was done: read offline, run, seen live. What was not._

## Question            (when the note answers one)
## Answer / Gist       the short version first, with how sure you are
## What already overlaps   or "nothing found", and where you looked
## Open questions
## Sources
- <title or name> (<author>), <URL or path>, read <date>. License: <as stated | none stated | not
  checked>. Took: <idea | formula | constants | structure | code | nothing>.
```

Only the status line and `Sources` are required. Add headings the thread needs and drop the rest.
With no outside source, write "none consulted". The line format is defined in `docs/provenance.md`,
"Recording sources"; if the two differ, that file wins. Vsynth and Jitter Tools files count as sources.

For a captured conversation, record the options set aside and why, not only the winner.

## While it is being written

- Separate what was observed from what was inferred, and tag the inferred.
- Attribute decisions, with a date. A recommendation of yours is not a decision.
- When an answer changes, add a dated addendum or a "superseded" banner; keep the old reasoning.

## Finishing

Add or update the note's entry in `ideas/INDEX.md` (status shorthand is defined at its top). If the thread is ready to
become a spec, say so in the reply and leave the spec to `specify-workflow`; the `Sources` list
carries into it.
