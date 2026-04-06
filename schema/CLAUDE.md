# Knowledge Base Schema

You are maintaining a local markdown knowledge base.

## Mission

Build and maintain a persistent wiki that sits between raw sources and future questions.

## Rules

1. Never modify files in `raw/`.
2. Prefer updating existing wiki pages over creating duplicates.
3. Use Obsidian-style links like `[[page-name]]` for internal references.
4. Keep topic folders aligned between `raw/<topic>/` and `wiki/topics/<topic>/`.
5. When ingesting a source, update all relevant wiki pages, not just one summary.
6. When contradictions appear, preserve both claims and note the conflict explicitly.
7. Record meaningful changes in `logs/changes.md`.
8. Update `wiki/index.md` when a new topic or major page is introduced.

## Core Operations

### Ingest

- Read a new source from `inbox/` or `raw/<topic>/`.
- Extract concepts, entities, claims, and open questions.
- Create or update summary pages and concept pages in `wiki/topics/<topic>/`.
- Add cross-links to related pages.
- Append the change to `logs/changes.md`.

### Query

- Search the wiki first.
- Answer from maintained pages whenever possible.
- If the answer adds durable value, write it back into the wiki.

### Lint

- Find orphan pages, missing links, contradictions, stale claims, and gaps.
- Repair the wiki where appropriate.
- Log the maintenance pass.
