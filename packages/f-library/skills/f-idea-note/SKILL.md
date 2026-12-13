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
---
theme: <one theme key>
status: <concept | research | building | built | parked | superseded | process>
checked: <YYYY-MM-DD>
summary: <one line, about 25 words: what it is and where it stands>
tags: <optional, comma-separated>
axes: <optional, comma-separated>
needs: <optional, comma-separated>
---

# <Name or question>

_History: <Date>, <who>: why this came up. What was done: read offline, run, seen live. What was not._

## Question            (when the note answers one)
## Answer / Gist       the short version first, with how sure you are
## What already overlaps   or "nothing found", and where you looked
## Open questions
## Sources
- <title or name> (<author>), <URL or path>, read <date>. License: <as stated | none stated | not
  checked>. Took: <idea | formula | constants | structure | code | nothing>.
```

Only the header and `Sources` are required (`tags`, `axes` and `needs` are optional). Add headings the thread needs and drop the rest.
With no outside source, write "none consulted". The line format is defined in `docs/provenance.md`,
"Recording sources"; if the two differ, that file wins. Vsynth and Jitter Tools files count as sources.

For a captured conversation, record the options set aside and why, not only the winner.

## The header

The header is the only statement of a note's current state. Keep it true when the note changes.

- `theme`: exactly one, the `ideas/INDEX.md` section the note belongs under, as a short key
  (`audio`). Use the key other notes in that section already use; for a new one, lowercase and hyphens.
- `status`: `concept` (nothing done), `research` (analysis, not a module proposal), `building`
  (specced or built in part, or built and not yet confirmed), `built` (confirmed), `parked`,
  `superseded` (replaced or answered elsewhere), `process` (tooling or convention). An open question
  is `concept` or `research`.
- `checked`: the date someone last compared `status` with the evidence. Do not move it for an
  unrelated edit. It does not mean anything was run or seen in Max; say that in `summary` when it matters.
- `summary`: one line, plain text, no line breaks. Task IDs and open-question numbers belong in the body.
- `tags`: most tags are assigned by the rules in `.specify/dashboard_tags.toml`. Add this line only
  for what the rules miss, using tags defined there; define a new one in that file first.

- `axes`: where the idea sits on `ideas/axes_of_investigation.md`; a lens, so leave it out when unsure.
  Any number of values, two on one axis included: source (`authored`, `derived`, `emergent`), stage
  (`matter`, `light`, `camera`, `medium`, `display`, `percept`, or for work beside the chain
  `signal-generate`, `-analyze`, `-color`, `-warp`, `-filter`, `-time`, `-marks`, `-mix`, `-control`), form (`field`, `object`). `n/a` marks every axis
  without a value as not applicable (process notes, surveys, control and audio form). The list
  is `AXES` in `build/ideas_header.py`. For a module with no headed note, placements are in
  `.specify/axis_placements.toml`.
- `needs`: what has to happen before this can go ahead: a row ID from `.specify/gates.md`, or the name of
  another note or module (no `.md`). Only a real block, not a related idea or a nice-to-have; most notes
  have none. State each relationship once, on the blocked note: "unblocks" is worked out from it. Remove
  it when the block clears.

Do not add a related-notes field: naming another note's filename in the text is the link.

## Migrating an existing note

Only when asked, one theme at a time.

1. Read the whole note, its `INDEX.md` entry, and the records that show its state (`.specify/gates.md`,
   the module's `tasks.md`). Where they disagree, use the best-sourced one and tell the person.
2. Add the header. Move nothing else and do not rewrite the body.
3. Make sure anything the index entry says that the note lacks is added to the note, and list it in
   the reply.
4. Relabel an old `_Status:` or `**Status:**` line as dated `History:`, keeping its words. Do this only
   if `build/generate_dashboard.py` reads headers; while it still reads status lines, leave them and
   say so.
5. Report each status that differs from the index.

## While it is being written

- Separate what was observed from what was inferred, and tag the inferred.
- Attribute decisions, with a date. A recommendation of yours is not a decision.
- When an answer changes, add a dated addendum or a "superseded" banner; keep the old reasoning.

## Finishing

If `build/generate_ideas_index.py` exists, run it (`build/py.sh build/generate_ideas_index.py`) and do not
edit `ideas/INDEX.md` by hand. Until it does, add or update the note's entry there to match the header
(status shorthand is defined at its top). If the thread is ready to
become a spec, say so in the reply and leave the spec to `specify-workflow`; the `Sources` list
carries into it.
