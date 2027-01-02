---
name: sessions
description: "Open documents and the user's sessions in SheetXL — stateful spreadsheet work: workbooks kept open between calls, attaching to what the user has open, per-run commits with undo/restore, commit history, the what-if workflow (experiment on a copy, verify, then apply), saving to disk, and the audited write path. Use whenever the SheetXL MCP server is connected. Triggers on: open document, list_open_documents, open_document, close_document, save_document, attach_session, detach_session, list_commits, commit, revert, restore, drift, copy, what-if, experiment, try it out, compare scenarios."
---

# Documents and Sessions — Stateful Spreadsheet Work

> Part of the SheetXL skills. Routing is the `sheetxl` skill's `SKILL.md`;
> `interactive.md` for working with the user (`highlight`, asking questions).

**In this file:** Start here · Tools · What is open · Attached to a session · History —
`list_commits` · Opening your own (files sent from the chat) · Experiments and what-ifs — copy first ·
The write path — `run` · Linking to cells · Agent operating rules · Reading a document

The MCP server gives you live read/write access to spreadsheet **documents**:

- **A document** is a workbook, known by its id. Every tool that reads, changes or saves one
  takes that id as `document`. It is one the user has open, where each of you sees the other's
  changes as they are made, or one you opened yourself.
- **A session** is a program the user has open (a browser tab, VS Code). It has any number of
  documents open. You attach to it to work with the user there.

**Scripting is the API here — the short tool list is deliberate.** The server
exposes finding, opening and saving as tools; every write goes through
`run`, which executes SDK TypeScript you author against the live workbook.
Writing code is the primary, fully supported path — not a fallback for missing
tools.

## Start here — before doing anything else

1. **Workbook files come through these tools, not the file system.** Do NOT
   read `.xlsx` or `.sxl` from disk — they are binary. (`.csv` is plain text:
   any tool may handle it; come through these tools when formulas, types, or
   structure matter.)
2. **Know what is open.** The `info` handshake (the `sheetxl` skill's `SKILL.md`) gives the ids of
   the open documents, and nothing else of them. Only one open: go on with its id. Call
   `list_open_documents` when several are open and you have to know which one is meant, when you need a name or a file,
   or to look again at any point. Every tool requires a `document` — pass the id of the
   workbook you mean; there is no default, and a call without one is refused
   rather than routed to whatever the user has open. When the user references
   a cell without naming a file ("what's wrong with B10?"), or says "the workbook I have
   open", they mean the one that is visible to them now, never a file on disk. When several
   could be meant, ask which.
3. **What the user has open is theirs.** You work in it, and never close it. To work in
   isolation, open your own with `open_document`.

## Tools

| Tool | Purpose |
|---|---|
| `info` | The handshake: environment, ids of the open documents, whether the user is watching. Read-only. |
| `grep` | Find cells by content or pattern. |
| `run` | Execute SDK TypeScript as one undoable commit — the write path, and every structured read (return the subject and it renders). |
| `list_open_documents` | Every document you or the user have open, with its name, its file, and whether the user sees it now. |
| `attach_session` | Attach to a session of the user's, by the `sign_in_key` and `session` their text gives, or by its id; answers the documents open in it. |
| `detach_session` | Leave it. It and its documents stay open for the user. |
| `open_document` | Open a workbook: new, from a `path`, a cloud `document` by its id, a file sent from the chat by its `upload` id, or a copy of the document `source` names. |
| `close_document` | Close a document you opened. |
| `list_commits` | A document's history: who changed what, when — the source of `commitId`s. |
| `revert_commit` | Undo a specific change by its `commitId`. |
| `restore_commit` | Go back to a previous commit. |
| `save_document` | Write a document to disk. No `path` (or its own file) saves back to the file it was opened from. Another `path` is a Save As: one you opened goes on as that file, under a new id the answer gives; for one the user has open it writes a copy. `overwrite` is needed only to replace a different existing file. Relative paths resolve against the workspace; format guidance is in the `sheetxl` skill's `SKILL.md`. |
| `get_document_link` | A link that opens the document in SheetXL in a browser, for the user to open. A file of this computer opens by it for them alone, where they are signed in to the account you are signed in to, while you run. |
| `highlight` | Mark ranges in the user's grid — see `interactive.md`. |

The feature vocabulary — what `getRegions` / `getCounts` take inside `run` — is
documented in `reading.md`.

## What is open

`list_open_documents` returns each document once, with:

- `document` — its id: pass this as `document`.
- whether it is **visible to the user now**, or when they last saw it; `not open for the user` for
  one only you have open. `highlight` only shows on one the user has open. `run` says the same of the document it ran in.
- `in session` — the user's sessions that have it open, and which of them you are attached to.
- `store` — where it is: `This computer`, `This browser` (it is only there) or `SheetXL Cloud`.
- `path` — its file, or `none`: one of a browser or of the cloud has none. Two workbooks of one name are told apart by the store, the path and the id. A copy says what it was `copied from`, and is named after it (`Budget.xlsx (copy)`).
- `unsaved` — it holds changes its file does not.
- `head` — the current commit id (pass as `original_commit_id` for a guarded write).

If a chat context chip is attached (value `<id>:<address>`), the part before `:`
is a document id.

Documents closed recently are listed in a section of their own.

### Attached to a session

The user copies a prompt from the agent pane in SheetXL and gives it to you: "Work with me in the
workbook I have open in SheetXL". When `info` gives one open document, it is that one: work in it by its id. Otherwise call
`list_open_documents` and work in the document that is visible
to them now; ask which when several could be meant. Naming a document the user has open
attaches you to its session by itself, and you can be attached to several. A browser tab can take
some seconds to be listed after the MCP server started: look again before you say that you can't
see the workbook.

The text also gives a command, `npx -y sheetxl setup --session <id> --key <key>`. It is for an agent
that does not have these tools: do not run it, and take what it names. Pass both to `attach_session`, the key as
`sign_in_key`: it signs you in to the user's SheetXL account, and the answer lists the documents open
there. The key works once, for a few minutes, and is a secret: never repeat it, or write it anywhere. It can take the user a moment,
since their browser may ask them first. When the answer says that the session is not there
yet, tell them what it says and call again with the `session` alone. A text with `--session` and no key is
for an agent that is signed in: pass the `session`, and when the answer says you are not signed in, do what it says. Where the text gives a temporary
code in place of a key, pass that as `temporary_code`.

From then on:

- **You are told what happens there.** What the user opens and closes in it is announced at
  the top of your next tool result, by its id alone when that is an answer of `info` or `api`. You need not poll.
- **An id always means the same workbook.** When the user shares it, or saves it for the first
  time, it goes on under a new id. A call with the old one goes through, and the answer
  gives the new one: use it from then on.
- **You go with it into SheetXL Cloud.** When the user shares the workbook, you go on in it as they
  do, and nobody signs in for you. When you cannot, the result says why and what the user can do: tell
  them. `run` still reads the workbook as it was; a write is refused until you are let in.
- **A workbook they closed is refused.** When they opened another in its place, or made a
  Save As, a call that names the one before does nothing. The answer names what the session has open now:
  make the call again with that id if it was meant for it. To go on in the one they closed,
  `open_document` with its id; do that when the work they asked for is not finished, and say so.
- **`detach_session` leaves it.** Nothing changes for the user. Naming one of its documents
  attaches you again.
- Only the user's own sessions are listed. Somebody else's session on the same workbook
  is not one you can attach to.

When a key or a code is not taken, or no session has the id you were given, ask the user to copy the prompt again.

## History — `list_commits`

`list_commits(document, limit?)` returns the document's commit log, newest
first — `commitId`, description, and who wrote it (or unattributed). It
is how you obtain a `commitId` for `revert_commit` / `restore_commit`.

**Read it in order, whole.** Coming back to a document, or working alongside a user,
start here: *"three commits since you last looked, two of them not mine"* is the
signal that your assumptions about the workbook may be stale — re-read before
writing. The order matters as much as the authors: a change of theirs that
landed after yours may have moved what you wrote.

## Opening your own

1. `open_document` with nothing (a new workbook), a `path` (from
   disk), or a `source` (a copy of an open document, the user's included, for
   safe experiments). It returns the `document` id.
2. Make changes with `run` (below).
3. `list_commits` to read the history; `revert_commit` / `restore_commit` to undo.
4. `save_document` to persist the result to disk — commits live in the document's history;
   the file only changes when you save.
5. `close_document` when done. What was not saved is kept, and is given back when it is opened again.

### Files sent from the chat, and documents in SheetXL Cloud

A workbook the user attaches in a chat reaches this server in two steps. The
SheetXL connector's `upload_document` takes the file and answers an **upload
id**; `open_document` with `upload: <id>` (and nothing else) opens it here as a
new workbook named after the file, saved nowhere yet: its first `save_document`
needs a `path` on this computer. The upload id works for a day, and only for the
person who sent the file. `open_document` with `document: "sheetxl-…"` opens a
document of SheetXL Cloud by its id, shared live with whoever else has it open.

You work signed in to the user's SheetXL account, which is free, unless a license key is
set for the computer. The first call that works in a workbook opens the browser for the user to sign in and
waits a little; if the sign-in is not done by then, it fails saying so: tell the
user to finish in the browser, then make the same call again. `info` and `api` need no sign-in, and neither do the commands of `sheetxl`. `info` says whether
you are signed in, and whether they let you change anything.

## Experiments and what-ifs — copy first

Any work you are not yet sure you want is done on a **copy**, not on the
original: a risky multi-step restructure, "what happens to the totals if this
assumption changes", comparing two approaches before committing to one. A copy
is cheap to make, free to discard — and the original never
sees the experiment.

The loop:

1. **Copy** — `open_document` with `source: <document>`.
   Works on any open document, including the user's.
2. **Try** — make the changes with `run` in the copy.
3. **Verify** — read the results back off the copy; compare against the original
   by running the same read in both ("original says X, the copy says Y"
   is one `run` in each).
4. **Apply or discard** — make the verified change in the original as a fresh
   `run` (in one the user has open, guarded by `original_commit_id` — they may
   have edited meanwhile); or just `close_document` the copy and nothing ever
   happened.

Do **not** re-play the experiment on the original by saving the copy over its
file — the copy's history includes the dead ends, and where the user has it open the
file is not the workbook (what they have not saved is). The copy is where you
*learn* the change; the original is where you *make* it, once, cleanly.

Two degenerate forms are already safe without a copy: a `revert_commit` after a
single bad commit (every `run` is undoable), and a pure read — reading never
needs isolation. And `createFormula` is the zero-cost end of the same
spectrum: a one-formula what-if that commits nothing (`analysis.md`).

On the **CLI**, `sheetxl open-document --source <id>` copies an open document in the same way
(`cli.md`). For a workbook file, the same discipline is a file copy — work on a
duplicate, or simply withhold `--save` until the run's output proves the change,
since nothing touches disk without it.

## The write path — `run`

The source comes from exactly one of two parameters — never both: `code` (the
source as a string) or `path` (a local file this server reads). Which to use, and
what the code means once it arrives — snippet versus script, the context, the
ambient `SheetXL` API — is `scripting.md`. Either form executes as a single
undoable commit in the document.

Both forms:

- Always pass a `description` — it becomes the undo/commit label.
- On success you get a `commitId`; use it with `revert_commit`.
- To guard against concurrent edits, pass `original_commit_id` (the document's
  `head`); if the document changed since, the write is rejected with
  `status: "drift"` — re-read and retry.
- If compilation fails, the report lists positioned diagnostics with a `fix`
  for each — apply them and call `run` again.

### In a document the user has open

The read tools, `run`, `revert_commit` and `restore_commit`
all work there — edits land in the user's grid the
moment they commit, and the user can undo them there (Ctrl+Z). Make the change they
asked for, then say what you changed and where; ask first if the request is unclear
or the change goes beyond it. `revert_commit` and `restore_commit` take back only changes
you (or another assistant) made for them: a change the user made is theirs to undo.
`save_document` with no `path` saves the user's file; another `path` writes a copy, and
theirs stays as it is. Because the
user may also be editing, pass `original_commit_id` on writes so a concurrent
edit is caught as `drift` rather than silently overwritten. The full rules are `interactive.md`.

## Linking to cells (workbooks open in VS Code only)

When you cite a cell or range of a workbook the user has open in **VS Code**, render it as a
clickable deep link so the user can jump straight to it. Clicking the link
reveals that workbook and selects the range in the grid.

Markdown form — link the address text to a `vscode://` URI:

```text
[Sheet1!B10](vscode://sheetxl.sheetxl-vscode/select?session=<document>&range=Sheet1!B10)
```

- `session` — the document's id (from `list_open_documents`).
  Include it whenever more than one workbook is open; if you omit it, the link targets the active one.
- `range` — a sheet-qualified address (`Sheet1!A1:B4`) or a named range. URL-encode
  it (a space becomes `%20`, `!` may stay literal).
- The link text is yours — use the human-readable address (e.g. `Sheet1!B10` or
  "the total"), not the URI.

Do **not** emit these links for a document only you have open — there is
no grid to reveal. Prefer linking the specific cells you reference in prose
(totals, errors, the range you changed) rather than every address.

## Agent operating rules

- Do not perform arithmetic or computation on cell values yourself — the
  calculation engine handles this correctly. To compute: write a formula
  (e.g. `=SUM(A1:A10)`) or use the SDK via `run`, and let the engine evaluate.
- Use cell values to understand what the user sees and to write back what the
  user would type. The value-encoding contract (the `'` prefix and friends) is
  the `sheetxl` skill's `SKILL.md` — it applies to every tool input and response carrying
  cell data.

## Reading a document

Reading routes through two tools. `grep` takes an **A1-scoped** pattern search
(a range, `Sheet1!A1:D9`, or a bare sheet name for its used range); everything
else is `run`, where naming a subject in code *is* how you describe it. Which
subject answers which question is `reading.md`; the order to take them in is
the `sheetxl` skill's `SKILL.md`.

Every response is self-describing — it names what it does *not* contain
(truncated, or a different lens available), so the next call is always obvious.
Elision is explicit; results are never silently truncated.
