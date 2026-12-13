# Preflight Part 2a: how to run the fresh-context review

The rubric is `review-rubric.md` (R1 to R5, ground rules, report format). This file is the procedure for
the session that closes a module. `SKILL.md` links here (edit pending, preflight T030).

## Before starting

1. Part 1 is green: `build/py.sh build/preflight.py f_name` shows no RED (exempt and owed lines are fine).
   Review text that a failing check will change anyway is wasted.
2. **State the run count and cost first, and wait for Matt's go:** "one reviewer run, one subagent, model
   <m>, about <n> tokens in (six short inputs), one report out." One run per module per close. A re-review
   after fixes is a second run and is stated again.

## What the reviewer is given

A fresh subagent (Agent tool, general-purpose or a cheaper model), with no fork of the session. The prompt
contains the rubric path, the module name and the six inputs, and nothing about how the module was built or
what the session thinks of it:

| Input | How to get it |
|---|---|
| Helpfile comment boxes, text only | `python3 -c "import json,sys; [print(b['box']['text']) for b in json.load(open('package/help/f_name.maxhelp'))['patcher']['boxes'] if b['box'].get('maxclass')=='comment']"` |
| `docs/f-reference/f_name.md` | the file |
| The module's spec | `.specify/f_name/spec.md`, or `.specify/stable/f_name/spec.md` |
| README row | the one line for `f_name` in the Patches table |
| Status line | the module's current status line in its `tasks.md` (the header or latest status entry) |
| Credit records | the module's lines in `package/credits.md` and its row in `docs/provenance.md` (`grep f_name`) |

Prompt template:

```
You are reviewing ONE f_ module, f_name, against /path/to/review-rubric.md. Read that file first and follow it.
Report only: edit no file, run no command that writes. Your inputs are the paths below and nothing else;
do not open other files. <the six inputs, as paths or pasted text>
Return the report in the rubric's format.
```

If an input does not exist (a module with no helpfile, no spec), pass what exists and list the rest as
`inputs missing`; the reviewer reports it under the rules it affects. Do not substitute a summary written
from the session's memory.

## What the main session does with the report

1. Read it against the sources for any fail or concern you intend to act on. The reviewer is advisory and can
   be wrong; it never ticks or closes anything.
2. Show Matt the overall line and every fail. Matt decides what to fix.
3. Fixes are made by the session, then the report is stale: re-run (stating cost again) or say the review
   predates the fixes.

## How it is recorded

One line in the module's `tasks.md`, under the closing task:

> reviewed offline by Claude (fresh context), YYYY-MM-DD: R1 pass, R2 concern, R3 pass, R4 pass, R5 pass;
> report <path or "pasted below">; advisory, Matt decides.

Never "verified", never a tick by itself, never worded as a live look. The report's `not covered` line
(Max behavior, patcher contents) stays attached to it. Part 2b is separate: Matt's live look, listed as owed
until he records it.
