---
name: interactive
description: "SheetXL attended mode: working with a human who has the workbook open right now. The rules for working in their workbook, the highlight tool (mark ranges in their grid — a ranked, individually labelled list of findings they can walk; asks nothing), asking the user questions in chat with the cells highlighted, and safe experimentation on copies. Load whenever the user has a workbook open, or when guiding a user in the live UI. Triggers on: attended, highlight, mark ranges, show the user, present, presence, ask the user, guide user, draw attention."
---

# Interactive — Working With a Human

> Part of the SheetXL skills. Routing is the `sheetxl` skill's `SKILL.md`;
> `sessions.md` for documents, sessions and cell deep links.

**In this file:** Attended-mode rules · Showing cells — `highlight` · Asking the
user · Common patterns

You are attended when a human has a workbook open **right
now**. This reference covers the rules that keep you and the user in the same
reality, and the tools for communicating spatially in their UI.

## Attended-mode rules

1. **What the user sees is the context.** Unqualified references ("B10", "this
   sheet") mean the workbook visible to them now — never a file you find on
   disk. `list_open_documents` says which that is, and each `run` whether the one it ran in is.
2. **Work in it only as the open document** (`run` with its `document` id).
   Editing the underlying file via CLI or SDK forks state the user's UI cannot
   see.
3. **What they have open is theirs to close.** You attach to their session and detach from it (`sessions.md`
   §"Attached to a session"). For your own isolated work, open a document of your own.
4. **Experiment on a copy, not on the user.** To try something risky against what
   they have open, copy it (`open_document` with `source`), verify the result
   there, then make the verified change in theirs (guarded by
   `original_commit_id`). The full what-if loop is `sessions.md` §"Experiments
   and what-ifs".
5. **Narrate spatially.** When you change or discuss cells the user is looking
   at, point — `highlight` a range, and deep-link the addresses you cite in prose
   (`sessions.md`). A highlight beats a cell address in prose.
6. **Keep their calculation mode, and know what a ranged calculation leaves.** In
   manual mode an edit leaves its readers stale until
   `wb.getCalculation().calculate()` (Excel's F9); `isCalculationRequired()` says
   whether anything is. `calculate({ ranges })`, like `range.calculate()`, is
   Excel's `Range.Calculate`: it evaluates only the formulas in the ranges. Readers outside them stay stale, and
   no data table runs, even one inside the ranges. In manual mode a refresh,
   `calculate({ full: true, external: true })` (Excel's Refresh All), asks again
   only for what formulas read from outside and calculates nothing else. Before
   you read results that depend on a change, run a plain `calculate()`.

## Showing cells — `highlight`

`highlight` is UI-only: it never modifies workbook data, and it needs a document
the user has open — one only you have open has no grid to render into. It will not pretend
otherwise: it then tells you nothing was marked. Take it at its word
rather than narrating a highlight the user cannot see.

It **resolves its addresses before rendering anything** — a range that does not
exist is an error naming the reason, not a silent miss, and what comes back is
what the grid actually marked (sheet-qualified). If you sent `B2` you will see
`Sheet1!B2`.

(The selection itself belongs to the user — point with `highlight` and deep
links; never move their cursor.)

### Intents and review order — it asks nothing

`highlight` is **declarative within its intent**. A `finding` or `question` call
**adds** a list the user reviews alongside the earlier ones, and those stay until
the user dismisses them, one at a time or all together. An empty `ranges` clears
the intent you pass, and only that one. Nobody has to respond.

`working` is different: it is your **cursor** — the one range you are about to
write. It replaces your previous `working` mark and clears itself as soon as the
workbook changes (your write landing, or the user's own edit) or you highlight
anything else. The user never manages it and never sees it in their findings, so
never use it for something you want them to look at.

- `ranges` — `{ range, label? }` entries. **The order is the order the user walks
  them**, so rank a findings list by what matters, not by what your scan hit
  first. Each entry carries its own `label` because that is what the user reads
  on arriving at it — one label across seven findings says the same thing at
  every stop.
- `intent` — what the marking means: `finding` (look at this — the default),
  `question` (these are the candidates; judge them), `working` (I am about to
  write here — one range).

**This is how you hand over a list of results.** An audit that found six
suspicious cells is one call, ranked, each with its own reason — the user steps
through it in the grid instead of reading six addresses out of a chat message
and clicking each one:

```text
highlight {
  ranges: [
    {range: "P&L!D69", label: "hardcoded — the rest of the row is =-(D44+D54)"},
    {range: "P&L!F12", label: "sign flipped vs. the column"},
    {range: "P&L!B7",  label: "General format in a currency column"}
  ],
  intent: "question"
}
```

It also narrates a single edit:

1. Before the edit — `highlight` the target with `working`. It shows while your
   write runs and clears itself when the write lands.
2. After the edit — `highlight` what changed as a `finding`, and say what you did
   in prose with deep links.

A walkthrough — several places, explained in order — is a `finding` list, not a
series of `working` marks: the user steps through it at their own pace.

## Asking the user

Ask in your reply, in the chat, and wait for their answer there. When the
question is about cells, `highlight` them first — as a `question` when they are
candidates to judge, a `finding` when it is one place — and deep-link the
addresses you cite (`sessions.md`), so the user sees exactly what you are asking
about. Ask only what is genuinely theirs to decide — a missing input, a
destructive choice — and put related questions in one message.

## Common patterns

### Orient the user before making changes

```text
highlight {ranges: [{range: "Sheet1!B2:D8", label: "Updating these prices"}], intent: "working"}
→ run (the edit, in the user's document)
→ highlight {ranges: [{range: "Sheet1!B2:D8", label: "Updated — 3 cells changed"}], intent: "finding"}
```

### Flag errors found during analysis

One `highlight` with `question` intent, ranked worst-first, each entry labelled
with its reason. The grid shows *where* and *why* together; your prose adds what
you propose to do about it.

### Ask before a destructive change

```text
highlight {ranges: [{range: "Budget!D69", label: "hardcoded where the column computes"}], intent: "finding"}
→ in your reply: "D69 is hardcoded where the rest of the row is =-(D44+D54).
  Replace it with the formula, or keep it?"
```

Several decisions that belong together are one `question` highlight, each range
labelled with its question, and one message that lists them — not a series of
messages.

### Walk a user through a model

Highlight each range in turn as you explain it in chat — inputs, then the
formulas that consume them, then the output — one `working` highlight per step,
each replacing the last.
