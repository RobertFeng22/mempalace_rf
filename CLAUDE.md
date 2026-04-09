# MemPalace

AI memory system — store everything verbatim, find anything via semantic search.
Local, free, no API key required.

## Project Structure

- `mempalace/` — Core Python package
  - `mcp_server.py` — MCP server with 19 tools (read/write/KG/diary)
  - `cli.py` — CLI command dispatcher
  - `layers.py` — 4-layer memory stack (L0-L3)
  - `miner.py` — Project file ingestion
  - `convo_miner.py` — Conversation ingestion (Claude/ChatGPT/Slack)
  - `searcher.py` — Semantic search engine (ChromaDB)
  - `knowledge_graph.py` — Temporal entity-relationship graph (SQLite)
  - `palace_graph.py` — Room navigation and tunnel detection
  - `dialect.py` — AAAK compression format
  - `config.py` — Configuration system
- `hooks/` — Auto-save hooks for Claude Code and Codex CLI
- `benchmarks/` — LongMemEval, LoCoMo, MemBench runners
- `tests/` — Unit tests

## Tech Stack

- **Vector DB**: ChromaDB 0.5-0.6 (PersistentClient)
- **Embeddings**: all-MiniLM-L6-v2 (Chroma default)
- **KG Storage**: SQLite (local)
- **Dependencies**: chromadb>=0.5.0,<0.7, pyyaml>=6.0

## Skills

This project provides Claude Code skills in `.claude/skills/`:

- `/mempalace` — Main overview and memory protocol
- `/mempalace:init` — Install and setup
- `/mempalace:mine` — Mine projects and conversations
- `/mempalace:search` — Search memories
- `/mempalace:status` — Palace overview
- `/mempalace:save` — Save session to palace
- `/mempalace:help` — Help and tool reference

## Running Tests

```bash
python -m pytest tests/
```

## MCP Server

```bash
# Register with Claude Code
claude mcp add mempalace -- python -m mempalace.mcp_server
```
