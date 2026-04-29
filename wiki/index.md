---
title: Wiki Index
type: overview
updated: 2026-04-29
---

# Wiki Index

Content catalog for this knowledge base. Updated on every ingest. Read this first when answering queries to find relevant pages.

---

## Sources

- [[sources/cadence-skill-data-structure-ref]] — SKILL reference: arrays, vectors, tables, structs, defvar, defprop, type. (2026-04-29)
- [[sources/cadence-skill-list-function-ref]] — SKILL reference: all list operations — construction, access, concat, remove, modify, predicates. (2026-04-29)

---

## Entities

- [[entities/cadence-skill]] — The Cadence SKILL language: Lisp dialect used in Virtuoso/EDA tools. Data types, naming conventions, key sources.

---

## Concepts

- [[concepts/skill-arrays-and-vectors]] — Fixed-size zero-indexed arrays; `declare`, `makeVector`, `vector`, `arrayref`, `setarray`.
- [[concepts/skill-association-tables]] — Key-value lookup: `makeTable` (hash) vs alists (`assoc`/`assq`/`assv`); comparison and tradeoffs.
- [[concepts/skill-destructive-operations]] — In-place mutations: `remd`/`nconc`/`setcar`/`rplac*`; caveats and `tconc` pattern.
- [[concepts/skill-lists]] — List construction, access, concat, removal, modification; `car`/`cdr`, `tconc`, performance guide.
- [[concepts/skill-predicates]] — `p`-suffix predicate convention; `listp` vs `pairp`/`dtpr`; `type`/`typep`.
- [[concepts/skill-structs]] — `defstruct`: named slot collections, `make_<name>`, `copy_<name>`, dynamic slots.

---

## Queries

*(none yet)*
