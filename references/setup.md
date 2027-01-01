---
name: setup
description: "Fallback install instructions for when SheetXL is not available and `sheetxl info` cannot run — bootstrap requirements (Node), per-client MCP registration, the VS Code extension, and skills installation. The primary path is `npx -y sheetxl setup`; use this reference only when no SheetXL surface can run in this environment."
---

# Setup — Fallback Instructions

> Part of the SheetXL skill suite. The **primary** setup path is dynamic:
> `npx -y sheetxl setup` sets SheetXL up for the agent that runs it,
> and `npx -y sheetxl info` reports what is missing. Use
> this reference only when neither can run here (no shell, or no Node yet) — its
> job is to give the human the instructions to run elsewhere.

## Requirements

- **Node.js** 22 or later with `npm`/`npx` on PATH — everything below
  is delivered through npm.

## The one-command path (preferred)

Run it yourself, with the `--session` and `--key` of the text the user gave you, if it has them:

```bash
npx -y sheetxl setup
```

It installs SheetXL in the client you run in by that client's own installer (the plugin in
Claude Code and Codex, the extension in VS Code, the skills in any other), signs you in to the
user's SheetXL account, connects you to their session, and says each step. It then prints
the commands to work with at once: the client offers the MCP tools from its next session on.
A plugin or an extension that is there and older is updated, on its channel; one that is turned off, or of
the other channel, is left as it is.
It never writes a client's settings; where a client needs that, it prints the text to add.

Run by a person in a terminal of their own, it prints the commands for each client instead,
and installs nothing.

## Manual steps (when the one-command path is unavailable)

Each step is optional and independent. Confirm before installing anything into a
user's editor or client configuration.

**Skills** (ambient knowledge for any agent):

```bash
npx -y skills add sheetxl/skills -g --all
```

**Engine/CLI** (zero-install via npx, or global):

```bash
npx -y sheetxl info            # zero-install: npx fetches and caches
npm install -g sheetxl         # or: global install
```

**MCP server** (open documents, audited edits, undo — and human detection):

- Claude Code or Codex: the `sheetxl` plugin carries the server and this skill —
  `claude plugin marketplace add sheetxl/skills` then `claude plugin install sheetxl@sheetxl`
  (Codex: `codex plugin marketplace add sheetxl/skills`, `codex plugin add sheetxl@sheetxl`).
  The server alone: `claude mcp add sheetxl -- npx -y @sheetxl/mcp`
- Other clients: add to the client's MCP configuration:

  ```json
  { "command": "npx", "args": ["-y", "@sheetxl/mcp"] }
  ```

- Newly registered servers usually attach at the next session — say so, and do
  not claim the MCP tools until they are actually connected.

**VS Code extension** (human in the loop: the workbook open beside you, live highlights,
prompts). Ask first — this installs software into their editor:

```bash
code --install-extension sheetxl.sheetxl-vscode
```

A running VS Code window needs a reload to activate it; if the `code` command is
not on PATH, point the user to the marketplace instead.

## If something fails

Run `npx -y sheetxl info` and report its diagnostic output. Do not fall back to
editing spreadsheet files with generic tools — `.xlsx` / `.sxl` are binary.
