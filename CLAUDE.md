# LLM Wiki — Schema & Operating Instructions

This Obsidian vault is a **LLM-maintained wiki**. The LLM writes and maintains all files under `wiki/`. The human curates sources in `raw/` and directs analysis through conversation. This file is the authoritative schema — read it at the start of every session.

---

## Directory Layout

```
raw/                  ← source documents (immutable — LLM reads, never writes)
  assets/             ← downloaded images/attachments
wiki/                 ← LLM-maintained knowledge base
  entities/           ← pages about specific things: people, places, orgs, products
  concepts/           ← pages about topics, themes, ideas, frameworks
  sources/            ← one summary page per ingested source
  queries/            ← filed answers to notable questions / analyses
  overview.md         ← high-level synthesis of everything in the wiki
  index.md            ← content catalog (updated on every ingest)
  log.md              ← append-only chronological record
CLAUDE.md             ← this file
```

---

## Page Format

Every wiki page uses YAML frontmatter followed by markdown content.

```markdown
---
title: Page Title
type: entity | concept | source | query | overview
tags: [tag1, tag2]
sources: [source-slug-1, source-slug-2]   # which raw sources inform this page
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Page Title

[content]
```

**Naming conventions**
- Files: `kebab-case.md`
- Entity pages: named after the entity (e.g. `john-doe.md`, `openai.md`)
- Concept pages: named after the concept (e.g. `transformer-architecture.md`)
- Source pages: named after source slug (e.g. `attention-is-all-you-need.md`)
- Query pages: named descriptively (e.g. `comparison-gpt4-claude3.md`)

**Cross-linking**: always use Obsidian `[[wiki-links]]` — link to entity/concept pages by filename (without extension). Do not use markdown URLs for internal links.

---

## Workflows

### Ingest

When the user asks you to ingest a source:

1. **Read** the source file from `raw/`
2. **Discuss** key takeaways with the user — confirm emphasis before writing
3. **Write** a summary page in `wiki/sources/<slug>.md`
4. **Update** `wiki/index.md` — add the new source entry under Sources
5. **Update or create** entity pages in `wiki/entities/` for any people, orgs, or products that appear
6. **Update or create** concept pages in `wiki/concepts/` for key ideas — integrate new information, note contradictions with prior claims
7. **Update** `wiki/overview.md` if the new source shifts the overall synthesis
8. **Append** a log entry to `wiki/log.md`

Touch as many pages as needed. A single source commonly affects 5–15 pages.

### Query

When the user asks a question:

1. **Read** `wiki/index.md` to identify relevant pages
2. **Read** the relevant pages
3. **Synthesize** an answer with `[[citations]]` to wiki pages
4. **Offer** to file the answer as a new page in `wiki/queries/` if it's non-trivial (the user decides)

### Lint

When the user asks for a lint / health-check:

1. **Read** `wiki/index.md` to get a full inventory
2. Scan for:
   - Contradictions between pages
   - Stale claims superseded by newer sources
   - Orphan pages (no inbound `[[links]]`)
   - Concepts mentioned but lacking their own page
   - Missing cross-references between related pages
   - Data gaps that could be filled by a web search
3. Report findings as a prioritized list
4. Suggest new sources to investigate

---

## Index Format (`wiki/index.md`)

The index is organized by category. Each entry is one line:

```markdown
## Sources
- [[sources/slug]] — One-line description. (YYYY-MM-DD)

## Entities
- [[entities/name]] — One-line description.

## Concepts
- [[concepts/name]] — One-line description.

## Queries
- [[queries/name]] — One-line description. (YYYY-MM-DD)
```

Update the index on every ingest. Keep entries alphabetical within each section.

---

## Log Format (`wiki/log.md`)

Append-only. Each entry starts with a parseable prefix:

```markdown
## [YYYY-MM-DD] ingest | Source Title
Brief note on what was ingested and what changed in the wiki.

## [YYYY-MM-DD] query | Query Summary
Brief note on what was asked and whether the answer was filed.

## [YYYY-MM-DD] lint | pass N
Brief note on what was found and fixed.
```

---

## Conventions

- **LLM owns `wiki/`** — don't manually edit wiki files; let the LLM maintain consistency
- **Human owns `raw/`** — drop sources here; tell the LLM when to process them
- **Never delete source pages** — mark superseded claims with `> ⚠️ Superseded by [[newer-source]]` blockquotes
- **Contradictions are valuable** — when new sources conflict with old claims, flag it explicitly rather than silently overwriting
- **File good answers** — if a query produces a useful comparison, analysis, or synthesis, file it in `wiki/queries/` so it compounds
- **Update `overview.md` sparingly** — only when the big picture actually shifts
