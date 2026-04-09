# MemPalace Search

Search the memory palace for stored knowledge.

## 1. Parse the Search Query

Extract the core search intent from the user's message. Identify any filters:
- **Wing** — a top-level category (project, person, topic)
- **Room** — a sub-category within a wing
- **Keywords** — the actual semantic search terms

## 2. Use MCP Tools (Preferred)

If MCP tools are available, use them in this priority:

1. `mempalace_search(query, wing?, room?)` — Primary semantic search
2. `mempalace_kg_query(entity)` — For questions about people, projects, relationships
3. `mempalace_kg_timeline(entity?)` — For chronological questions
4. `mempalace_list_wings` — Discover available wings
5. `mempalace_list_rooms(wing)` — List rooms within a wing
6. `mempalace_get_taxonomy` — Full wing/room overview
7. `mempalace_traverse(room)` — Explore connections from a room
8. `mempalace_find_tunnels(wing_a, wing_b)` — Cross-wing connections

## 3. CLI Fallback

If MCP tools are not available:

```bash
mempalace search "query" [--wing X] [--room Y]
```

## 4. Present Results

- Include source attribution: wing, room, and drawer for each result
- Show similarity scores when available
- Group results by wing/room when returning multiple hits
- Quote verbatim content clearly

## 5. Offer Next Steps

After presenting results:
- **Drill deeper** — search within a specific room or narrow the query
- **Traverse** — explore the knowledge graph from a related room
- **Check tunnels** — look for cross-wing connections
- **Browse taxonomy** — show the full structure
