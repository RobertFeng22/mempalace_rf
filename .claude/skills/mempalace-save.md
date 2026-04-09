# MemPalace Save

Save key information from the current session to the memory palace.

## When to use

- End of a productive session
- After important decisions, discoveries, or milestones
- When the user says "save this" or "remember this"
- When triggered by the auto-save hook

## Save Procedure

### 1. Identify what to save

Review the current conversation and identify:
- **Decisions made** — choices locked in, with reasoning
- **Facts learned** — new information about people, projects, preferences
- **Problems solved** — bugs fixed, issues resolved, with approach
- **Milestones reached** — features shipped, goals met
- **Important quotes** — verbatim statements worth preserving

### 2. Determine wing and room

- **Wing**: The project or person this relates to (e.g., `wing_myapp`, `wing_user`)
- **Room**: The specific topic (e.g., `auth-migration`, `gpu-pricing`, `riley-school`)

If unsure, call `mempalace_get_taxonomy` to see existing structure.

### 3. Check for duplicates first

Before filing, call `mempalace_check_duplicate(content)` to avoid storing
the same information twice.

### 4. File to palace

For each item worth saving:

```
mempalace_add_drawer(
  wing="wing_name",
  room="topic-slug",
  content="verbatim content — exact words, never summarized"
)
```

### 5. Update knowledge graph

For new facts about entities (people, projects):

```
mempalace_kg_add(
  subject="Alice",
  predicate="decided_on",
  object="GraphQL migration",
  valid_from="2026-04-09"
)
```

For changed facts, invalidate the old one first:

```
mempalace_kg_invalidate(subject="Alice", predicate="uses", object="REST API")
```

### 6. Write diary entry

Write a session summary in AAAK format:

```
mempalace_diary_write(
  agent_name="Atlas",
  entry="SESSION:2026-04-09|built.skill.files+claude.code.integration|★★★",
  topic="development"
)
```

### 7. Confirm to user

Tell the user what was saved:
- Number of drawers filed
- Knowledge graph updates
- Diary entry written
