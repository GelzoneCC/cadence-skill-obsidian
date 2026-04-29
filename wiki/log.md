# Wiki Log

Append-only record of ingests, queries, and lint passes. Each entry begins with a parseable prefix: `## [YYYY-MM-DD] type | description`.

To get recent entries: `grep "^## \[" wiki/log.md | tail -10`

---

## [2026-04-29] init | Wiki initialized
Directory structure and schema created. Wiki is empty — ready for first source ingest.

## [2026-04-29] ingest | cadence_skill_data_structure_ref + cadence_skill_list_function_ref
Ingested both SKILL reference documents together (related domain, ingested in one pass).

**New source pages:**
- `wiki/sources/cadence-skill-data-structure-ref.md` — arrays, vectors, tables, structs, type utilities
- `wiki/sources/cadence-skill-list-function-ref.md` — full list function reference with performance guide

**New entity pages:**
- `wiki/entities/cadence-skill.md` — SKILL language overview, type system, naming conventions

**New concept pages:**
- `wiki/concepts/skill-lists.md`
- `wiki/concepts/skill-arrays-and-vectors.md`
- `wiki/concepts/skill-association-tables.md`
- `wiki/concepts/skill-structs.md`
- `wiki/concepts/skill-predicates.md`
- `wiki/concepts/skill-destructive-operations.md`

**Notable findings:** `assoc`/`assq`/`assv` appear in both sources (alist lookup in data-structure-ref, list context in list-function-ref) — consolidated in `skill-association-tables`. The `remd` first-element caveat is a non-obvious gotcha flagged explicitly.
