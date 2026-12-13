# Preflight Part 2a: fresh-context review rubric

Used by a reviewer that has NOT seen the session that built or closed the module. It checks the text-checkable
half of Part 2 (`SKILL.md`). Whether the module looks right in Max is not here: that is Part 2b, Matt's live
look, and the reviewer cannot do it.

## Ground rules

- **Report-only.** The reviewer edits nothing: no helpfile, doc, README, tasks or spec. Its verdict is
  advisory; Matt decides, and the verdict never ticks a task by itself.
- **Input, and nothing else:** the helpfile's comment boxes (text only, read from `package/help/f_name.maxhelp`),
  `docs/f-reference/f_name.md`, the module's `spec.md`, its README Patches row, the status line in its
  `tasks.md`, and its lines in `package/credits.md` and the level table in `docs/provenance.md`. If one is missing, say so under the rule it affects; do not fill the gap from memory.
- **Quote, don't paraphrase,** the words each finding rests on (keep quotes short), with the file they came
  from. A finding with no quoted source is dropped.
- **Separate what was read from what was inferred.** The reviewer cannot see Max; anything about how the
  module behaves is inferred from text and says so.
- **Cost.** One reviewer run per module closed. State the run count before starting (the evals README rule).

## Rules

Each gets `pass`, `concern` or `fail`, one or two sentences, and the quotes.

**R1. The digest says what the module is for, not just what it is.**
Pass: the digest (and the doc's own framing) says when you would reach for this module, or over which
neighbor, or what effect it is chasing. Fail: it only names the mechanism or lists parameters
("vecfield-driven chromatic streak"). Check the "for" against the doc and `spec.md`; a purpose the
reviewer cannot find in them is a fail, not something to invent.

**R2. Signal-flow comments describe the module's role in a chain.**
Pass: the recipe and wiring comments say what feeds it and what it feeds, in this module's terms, and name
the specific pairing if it only makes sense in one (for example a field module feeding a scalar inlet).
Fail: a generic "feed X into inlet Y", or a chain the doc does not support. Concern: correct but generic
where the doc shows a specific pattern.

**R3. Status caveats agree across README, tasks and helpfile.**
Compare the README row's warning mark or wording, the `tasks.md` status line, and the helpfile digest.
Pass: the same caveat, in the same words, in all three, or no caveat anywhere and nothing in the spec or
tasks contradicting that. Fail: one source calls it unverified, paused or unfinished and another reads as
finished. List each disagreement as `source A says ..., source B says ...`.

**R4. References are real, not a stub.**
Fail: "See docs/f-reference/f_name.md" alone, or a citation that is a placeholder. Pass: the
helpfile's references block carries the doc pointer and any real citation the doc has for the technique.
Concern: the doc has a citation the helpfile omits. Do not judge whether a citation is correct, only whether
it is present and the same in doc and helpfile.
Also compare the doc's `## Provenance` section with the helpfile credit line, the `credits.md` lines and the
level-table row. Fail: a source, author or license one of them states and another contradicts. Concern: one
names a source the doc's section does not.

**R5. The doc matches the shipped state.**
Compare `docs/f-reference/f_name.md` with the helpfile text, the README row and the `tasks.md` status:
parameter names, outlets, modes, defaults and limits they all state. Pass: no contradiction found.
Fail: a named contradiction, quoted from both sides. Concern: the doc is silent on something the other
three state. Contradictions with the shipped patcher are not checked here (no patcher is given); say so
in the report.

## Report format

```
module: f_name            date: YYYY-MM-DD       inputs missing: <none | list>
R1 pass|concern|fail  <one or two sentences>  "<quote>" (file)
R2 ...
R3 ...
R4 ...
R5 ...
overall: advisory only. <the one or two items Matt should look at first, or "nothing found">
not covered: Max behavior, patcher contents, anything that needs the module open (Part 2b).
```

## How it is recorded

In the module's `tasks.md`, as one line: "reviewed offline by Claude (fresh context), <date>: R1 .. R5
results, report at <path or pasted below>". It is never recorded as a live observation, and never as the
tick of a task (CLAUDE.md Claims: records say who observed what).
