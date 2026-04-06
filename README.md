# Knowledge Base

This repository is a local, file-based knowledge base designed for LLM-assisted research.

The model does not answer from raw files directly every time. Instead, it incrementally builds and maintains a persistent markdown wiki that sits between you and the raw sources.

## Core Idea

This setup follows a three-layer pattern:

1. `raw/`
Your immutable source material. Articles, transcripts, notes, PDFs, screenshots, exports, and datasets live here. These files are the source of truth and should not be rewritten by the LLM.

2. `wiki/`
The LLM-owned working knowledge layer. This is where summaries, concept pages, synthesis pages, comparisons, and cross-links live.

3. `schema/`
The operating rules for the LLM. This defines structure, naming, workflows, and maintenance expectations.

## Repository Structure

```text
.
├── inbox/
├── logs/
├── raw/
├── schema/
└── wiki/
    ├── index.md
    └── topics/
```

## Folder Roles

- `inbox/`: quick drop zone for uncategorized materials before they are sorted into a topic.
- `raw/`: topic-organized raw sources. Treat contents as read-only reference material.
- `wiki/topics/`: topic folders containing the actual knowledge base pages.
- `wiki/index.md`: master index to topics, major pages, and navigation.
- `schema/CLAUDE.md`: operating instructions for the LLM agent maintaining the wiki.
- `logs/changes.md`: append-only log of ingestion, updates, and maintenance passes.

## Topic Convention

For each topic, keep a parallel structure:

```text
raw/<topic>/
wiki/topics/<topic>/
```

Example:

```text
raw/llm-knowledge-bases/
wiki/topics/llm-knowledge-bases/
```

This keeps source material and synthesized wiki pages aligned without mixing them together.

## How This Works

The workflow is built around three operations.

### 1. Ingest

When a new source is added:

1. Put it in `inbox/` or directly into `raw/<topic>/`.
2. Ask the LLM to process it.
3. The LLM reads the source.
4. The LLM writes or updates summary and concept pages in `wiki/topics/<topic>/`.
5. The LLM adds cross-links to related pages.
6. The LLM updates `wiki/index.md` if needed.
7. The LLM appends a record to `logs/changes.md`.

One source should be allowed to update multiple wiki pages if that improves the overall graph of knowledge.

### 2. Query

When you ask a question:

1. The LLM should search the wiki first.
2. It should answer from the maintained markdown pages whenever possible.
3. If the answer reveals a durable insight, it can be filed back into the wiki as a new or updated page.

This makes the repository compound in value over time instead of recomputing everything from scratch.

### 3. Lint

Periodically ask the LLM to health-check the wiki for:

- orphan pages
- missing cross-links
- duplicate concepts
- stale claims
- contradictions across pages
- gaps worth researching next

Maintenance should update the wiki and record notable changes in `logs/changes.md`.

## Human vs LLM Responsibilities

### Human

- choose worthwhile topics
- curate raw sources
- ask sharp questions
- decide what matters

### LLM

- summarize sources
- maintain concept pages
- create cross-links
- surface contradictions
- keep indexes and logs current

## Writing Conventions

- Prefer markdown for wiki pages.
- Prefer Obsidian-style wiki links like `[[page-name]]` for internal references.
- Keep raw sources immutable.
- Keep topic names short, lowercase, and hyphenated.
- Update existing pages instead of creating near-duplicates.
- Store durable knowledge in the wiki, not only in chat.

## Suggested Page Types

Inside each `wiki/topics/<topic>/` folder, the LLM can create:

- source summaries
- concept pages
- entity pages
- comparison pages
- synthesis pages
- open questions

## Recommended Usage Pattern

1. Create a new topic folder in `raw/` and `wiki/topics/`.
2. Drop sources into `raw/<topic>/`.
3. Ask the LLM to ingest them into the wiki.
4. Ask questions against the wiki.
5. File useful answers back into the wiki.
6. Run periodic lint passes to keep the knowledge base healthy.

## First Topic Example

To start a topic on LLM knowledge bases:

```text
raw/llm-knowledge-bases/
wiki/topics/llm-knowledge-bases/
```

Then add transcripts, articles, or notes under `raw/llm-knowledge-bases/` and ask the LLM to build the first wiki pages.
