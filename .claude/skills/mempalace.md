# MemPalace — AI Memory System

AI memory palace. Store everything verbatim, find anything via semantic search.
Local, free, no API key. Highest published LongMemEval score (96.6% raw, 100% with rerank).

TRIGGER when: user mentions "memory", "remember", "palace", "mempalace", asks
"do you remember", wants to save/search/recall information across sessions, or
says "save this to memory".

---

## Quick Reference

| Sub-skill | Description |
|-----------|-------------|
| `/mempalace:init` | Install and set up MemPalace |
| `/mempalace:mine` | Mine projects and conversations |
| `/mempalace:search` | Search memories |
| `/mempalace:status` | Palace overview and stats |
| `/mempalace:save` | Save current session to palace |
| `/mempalace:help` | Help and tool reference |

---

## Memory Protocol (ALWAYS follow when MCP tools are available)

1. **ON WAKE-UP**: Call `mempalace_status` to load palace overview + AAAK spec.
2. **BEFORE RESPONDING** about any person, project, or past event: call
   `mempalace_kg_query` or `mempalace_search` FIRST. Never guess — verify.
3. **IF UNSURE** about a fact (name, gender, age, relationship): say "let me
   check" and query the palace. Wrong is worse than slow.
4. **AFTER EACH SESSION**: call `mempalace_diary_write` to record what happened,
   what you learned, what matters.
5. **WHEN FACTS CHANGE**: call `mempalace_kg_invalidate` on the old fact,
   `mempalace_kg_add` for the new one.

---

## MCP Tools (19 total)

### Palace (read)
- `mempalace_status` — Palace status and stats
- `mempalace_list_wings` — List all wings
- `mempalace_list_rooms` — List rooms in a wing
- `mempalace_get_taxonomy` — Full taxonomy tree
- `mempalace_search(query, limit?, wing?, room?)` — Semantic search
- `mempalace_check_duplicate(content, threshold?)` — Dedup check
- `mempalace_get_aaak_spec` — AAAK dialect reference

### Palace (write)
- `mempalace_add_drawer(wing, room, content, source_file?, added_by?)` — File verbatim content
- `mempalace_delete_drawer(drawer_id)` — Remove by ID

### Knowledge Graph
- `mempalace_kg_query(entity, as_of?, direction?)` — Query entity relationships
- `mempalace_kg_add(subject, predicate, object, valid_from?, source_closet?)` — Add fact
- `mempalace_kg_invalidate(subject, predicate, object, ended?)` — Mark fact as ended
- `mempalace_kg_timeline(entity?)` — Chronological entity story
- `mempalace_kg_stats` — Graph overview

### Navigation
- `mempalace_traverse(start_room, max_hops?)` — Walk graph from a room
- `mempalace_find_tunnels(wing_a?, wing_b?)` — Cross-wing connections
- `mempalace_graph_stats` — Connectivity overview

### Agent Diary
- `mempalace_diary_write(agent_name, entry, topic?)` — Write AAAK diary entry
- `mempalace_diary_read(agent_name, last_n?)` — Read recent entries

---

## CLI Fallback Commands

If MCP tools are not available, use the CLI:

```
mempalace init <dir>                  # Initialize palace
mempalace mine <dir>                  # Mine project files
mempalace mine <dir> --mode convos    # Mine conversations
mempalace search "query"              # Search memories
mempalace wake-up                     # Load L0+L1 context
mempalace status                      # Palace overview
mempalace split <dir>                 # Split large transcripts
mempalace compress                    # Compress storage
mempalace repair                      # Rebuild vector index
```

---

## Architecture

```
Wings (projects/people)       — top-level domains
  └── Rooms (topics)          — named ideas within a wing
        └── Closets (summaries) — L1 compressed pointers
              └── Drawers (verbatim) — L3 original chunks

Halls connect rooms within a wing.
Tunnels connect rooms across wings (same room in multiple wings).
```

### 4-Layer Memory Stack

| Layer | Name | Tokens | When |
|-------|------|--------|------|
| L0 | Identity | ~100 | Always loaded |
| L1 | Essential Story | ~500-800 | Always loaded |
| L2 | On-Demand | ~200-500 | Per topic |
| L3 | Deep Search | Unlimited | On query |

### AAAK Dialect (Compressed Memory Format)

- **ENTITIES**: 3-letter uppercase codes (ALC=Alice, JOR=Jordan)
- **EMOTIONS**: `*action markers*` (*warm*=joy, *fierce*=determined)
- **STRUCTURE**: Pipe-separated fields (FAM: | PROJ: | ...)
- **DATES**: ISO format. **COUNTS**: Nx (e.g. 570x)
- **IMPORTANCE**: 1-5 stars
- **HALLS**: hall_facts, hall_events, hall_discoveries, hall_preferences, hall_advice

---

## MCP Server Setup

```bash
# Register with Claude Code
claude mcp add mempalace -- python -m mempalace.mcp_server

# Or with custom palace path
claude mcp add mempalace -- python -m mempalace.mcp_server --palace /path/to/palace
```

## Auto-Save Hooks

Add to `.claude/settings.local.json` for auto-save every 15 messages:

```json
{
  "hooks": {
    "Stop": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "/path/to/mempal_save_hook.sh",
        "timeout": 30
      }]
    }]
  }
}
```
