# MemPalace Mine

Mine projects, conversations, and documents into the memory palace.

## 1. Ask what to mine

Ask the user what they want to mine and where the source data is located.
Clarify:
- Is it a project directory (code, docs, notes)?
- Is it conversation exports (Claude, ChatGPT, Slack)?
- Do they want auto-classification (decisions, milestones, problems)?

## 2. Choose the mining mode

### Project mining

```bash
mempalace mine <dir>
```

Mines code files, documentation, and notes from a project directory.

### Conversation mining

```bash
mempalace mine <dir> --mode convos
```

Mines conversation exports from Claude, ChatGPT, or Slack into the palace.
Supported formats: Claude Code JSONL, Claude.ai JSON, ChatGPT JSON, Slack JSON,
plain text with `>` markers.

### General extraction (auto-classify)

```bash
mempalace mine <dir> --mode convos --extract general
```

Auto-classifies mined content into decisions, milestones, and problems.

## 3. Optionally split mega-files first

If the source directory contains very large files, suggest splitting them
before mining:

```bash
mempalace split <dir> [--dry-run]
```

Use `--dry-run` first to preview what will be split without making changes.

## 4. Optionally tag with a wing

If the user wants to organize mined content under a specific wing, add the
`--wing` flag:

```bash
mempalace mine <dir> --wing <name>
```

## 5. Show progress and results

Run the selected mining command and display progress. After completion,
summarize:
- Number of items mined
- Categories or classifications applied
- Any warnings or skipped files

## 6. Suggest next steps

After mining completes:
- `/mempalace:search` — search the newly mined content
- `/mempalace:status` — check the current state of their palace
