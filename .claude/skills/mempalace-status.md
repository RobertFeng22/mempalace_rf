# MemPalace Status

Display the current state of the user's memory palace.

## Step 1: Gather Palace Status

- If MCP is available: Call `mempalace_status`
- If MCP is not available: Run `mempalace status`

## Step 2: Display Wing/Room/Drawer Counts

Present the palace structure counts:
- Number of wings
- Number of rooms
- Number of drawers
- Total memories stored

Keep the output concise — brief summary format, not verbose tables.

## Step 3: Knowledge Graph Stats (MCP only)

If MCP tools are available, also call:
- `mempalace_kg_stats` — knowledge graph overview
- `mempalace_graph_stats` — connectivity information

Present alongside the palace counts in a unified summary.

## Step 4: Suggest Next Actions

Based on the current state:

- **Empty palace**: Suggest `/mempalace:mine` to add data
- **Has data but no KG**: Suggest adding knowledge graph triples
- **Healthy palace**: Suggest `/mempalace:search` to query memories
