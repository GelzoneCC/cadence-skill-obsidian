# Cadence SKILL Obsidian Wiki

An [Obsidian](https://obsidian.md) vault and LLM-maintained knowledge base for the **Cadence SKILL language** — the Lisp-dialect scripting language embedded in Cadence EDA tools (Virtuoso, Allegro, etc.).

## Structure

```
raw/                  ← source documents (read-only inputs)
  assets/             ← images and attachments
wiki/                 ← LLM-maintained knowledge base
  entities/           ← pages about specific things (languages, tools, orgs)
  concepts/           ← pages about topics, ideas, and patterns
  sources/            ← one summary page per ingested source document
  queries/            ← filed answers to notable questions and analyses
  overview.md         ← high-level synthesis across all ingested sources
  index.md            ← full content catalog
  log.md              ← append-only session log
CLAUDE.md             ← schema and LLM operating instructions
```

## Current Coverage

| Category | Pages |
|---|---|
| Sources | `cadence-skill-data-structure-ref`, `cadence-skill-list-function-ref` |
| Entities | `cadence-skill` |
| Concepts | `skill-arrays-and-vectors`, `skill-association-tables`, `skill-destructive-operations`, `skill-lists`, `skill-predicates`, `skill-structs` |

## How It Works

This vault follows a **human-curates, LLM-writes** workflow:

1. Drop source documents (PDFs, Markdown, etc.) into `raw/`
2. Ask the LLM to **ingest** a source — it writes/updates wiki pages, the index, and the log
3. Ask **queries** — the LLM synthesizes answers from the wiki with `[[citations]]`
4. Ask for a **lint** — the LLM checks for contradictions, orphans, and gaps

The `CLAUDE.md` file is the authoritative schema — it defines page formats, naming conventions, and workflow steps. The LLM reads it at the start of every session.

## Key Insights (so far)

SKILL is essentially a Lisp with EDA-domain extensions. Its data model is classic Lisp (cons cells, car/cdr, alist lookup) with a C-like surface syntax to ease adoption for hardware engineers. Patterns to know:

- **Predicate suffix `p`** — all type-check functions end in `p` (e.g. `listp`, `arrayp`)
- **Destructive vs non-destructive pairs** — most operations have a safe copy and a fast in-place variant
- **`tconc`/`lconc` for list building** — the idiomatic alternative to repeated `append`
- **Reference semantics** — arrays and structs are assigned by pointer, not by value

## Opening in Obsidian

Clone this repo and open the root folder as an Obsidian vault. All wiki cross-links use `[[wiki-links]]` and will resolve correctly within Obsidian's graph view.
