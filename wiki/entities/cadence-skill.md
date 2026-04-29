---
title: Cadence SKILL
type: entity
tags: [cadence, skill, language, eda]
sources: [cadence_skill_data_structure_ref, cadence_skill_list_function_ref]
created: 2026-04-29
updated: 2026-04-29
---

# Cadence SKILL

SKILL is the scripting and extension language for Cadence EDA tools (e.g., Virtuoso). It is a Lisp dialect — lists are the central data structure, and many patterns (car/cdr, predicates ending in `p`, association lists) derive directly from Lisp heritage.

## Language Characteristics

- **Lisp dialect**: list-centric, prefix syntax for function calls
- **Dynamically typed**: type checked at runtime
- **Mutable structures**: most data structures support in-place modification
- **Syntax sugar**: `a[i]` for array/table access, `->` for struct slot access, `:` for range
- **Infix arithmetic**: supports `a[0] + a[1]` infix style alongside `plus` functions

## Core Data Types

| Type | Creation | Predicate |
|---|---|---|
| List | `list(...)`, `cons(...)` | `listp`, `pairp`, `dtpr` |
| Array | `declare(a[n])`, `makeVector(n)`, `vector(...)` | `arrayp`, `vectorp` |
| Association Table | `makeTable(name)` | `tablep` |
| Struct (defstruct) | `make_<name>(...)` | `defstructp` |
| Symbol | `'sym` | — |
| String | `"str"` | — |
| Integer (fixnum) | `123` | — |
| Float | `1.23` | — |

## Naming Conventions

- **Predicate functions** end with `p` suffix: `arrayp`, `listp`, `tablep`, `defstructp`
- **Destructive variants** of remove functions start with `remd`/`remdq`; modification functions use `rplac-`, `set-` prefix
- **Constructor functions** for structs are generated automatically as `make_<structname>`
- **Type prefixes in args**: `g_` = any type, `l_` = list, `s_` = symbol, `x_` = integer, `n_` = number, `o_` = object, `a_` = array

## Key Sources

- [[sources/cadence-skill-data-structure-ref]] — arrays, tables, structs, defvar, defprop
- [[sources/cadence-skill-list-function-ref]] — list operations

## Related Concepts

- [[concepts/skill-lists]]
- [[concepts/skill-arrays-and-vectors]]
- [[concepts/skill-association-tables]]
- [[concepts/skill-structs]]
- [[concepts/skill-predicates]]
- [[concepts/skill-destructive-operations]]
