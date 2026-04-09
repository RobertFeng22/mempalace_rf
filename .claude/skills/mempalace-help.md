# MemPalace Help

AI memory system. Store everything, find anything. Local, free, no API key.

---

## Slash Commands

| Command | Description |
|---------|-------------|
| `/mempalace` | Overview and memory protocol |
| `/mempalace:init` | Install and set up MemPalace |
| `/mempalace:search` | Search your memories |
| `/mempalace:mine` | Mine projects and conversations |
| `/mempalace:status` | Palace overview and stats |
| `/mempalace:save` | Save current session to palace |
| `/mempalace:help` | This help message |

---

## MCP Tools (19)

### Palace (read)
- `mempalace_status` — Palace status and stats
- `mempalace_list_wings` — List all wings
- `mempalace_list_rooms` — List rooms in a wing
- `mempalace_get_taxonomy` — Full taxonomy tree
- `mempalace_search` — Semantic search
- `mempalace_check_duplicate` — Dedup check
- `mempalace_get_aaak_spec` — AAAK dialect reference

### Palace (write)
- `mempalace_add_drawer` — Add a new memory (drawer)
- `mempalace_delete_drawer` — Delete a memory (drawer)

### Knowledge Graph
- `mempalace_kg_query` — Query entity relationships
- `mempalace_kg_add` — Add a fact
- `mempalace_kg_invalidate` — Mark a fact as ended
- `mempalace_kg_timeline` — Chronological timeline
- `mempalace_kg_stats` — Graph statistics

### Navigation
- `mempalace_traverse` — Walk the palace graph
- `mempalace_find_tunnels` — Cross-wing connections
- `mempalace_graph_stats` — Connectivity stats

### Agent Diary
- `mempalace_diary_write` — Write diary entry in AAAK
- `mempalace_diary_read` — Read recent diary entries

---

## CLI Commands

```
mempalace init <dir>                  Initialize a new palace
mempalace mine <dir>                  Mine a project (default mode)
mempalace mine <dir> --mode convos    Mine conversation exports
mempalace search "query"              Search your memories
mempalace split <dir>                 Split large transcript files
mempalace wake-up                     Load palace into context
mempalace compress                    Compress palace storage
mempalace status                      Show palace status
mempalace repair                      Rebuild vector index
```

---

## Architecture

```
Wings (projects/people)
  └── Rooms (topics)
        └── Closets (summaries)
              └── Drawers (verbatim memories)

Halls connect rooms within a wing.
Tunnels connect rooms across wings.
```

The palace is stored locally using ChromaDB for vector search and SQLite for
the knowledge graph. No cloud services or API keys required.

---

## Getting Started

1. `/mempalace:init` — Set up your palace
2. `/mempalace:mine` — Mine a project or conversation
3. `/mempalace:search` — Find what you stored
