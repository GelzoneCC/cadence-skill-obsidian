---
title: Overview
type: overview
sources: [cadence_skill_data_structure_ref, cadence_skill_list_function_ref]
created: 2026-04-29
updated: 2026-04-29
---

# Overview

This wiki is a reference knowledge base for the **Cadence SKILL language** — the Lisp-dialect scripting language embedded in Cadence EDA tools (Virtuoso, etc.).

## Current Coverage

Two official reference documents have been ingested covering SKILL's core data structures and list operations — the two most fundamental areas of the language.

## Emerging Thesis

SKILL is essentially **a Lisp with EDA-domain extensions**. The data model (lists as first-class citizens, cons cells, car/cdr, alist lookup) is classic Lisp. The surface syntax is more C-like (infix arithmetic, `a[i]`, `->` for struct access) to ease adoption for engineers coming from C/C++. Understanding the Lisp heritage unlocks the design rationale for almost every pattern in the language.

**Key design patterns identified so far:**
1. **Predicate suffix `p`** — all type-check functions end in `p`
2. **Destructive vs non-destructive pairs** — most operations have a safe copy variant and a fast in-place variant
3. **`tconc`/`lconc` for efficient list building** — the idiomatic alternative to repeated `append`
4. **Reference semantics for arrays/structs** — assignment copies a pointer, not the data

## Open Questions

- What SKILL functions cover string manipulation, I/O, and control flow?
- How do SKILL functions interact with Virtuoso database objects (cells, layers, nets)?
- What are common SKILL scripting patterns for automation in Virtuoso layouts?

## Key Tensions

- `assoc` family searches alists (lists of lists) and also has a table overload in `append` — two different key-value mechanisms with overlapping nomenclature. [[concepts/skill-association-tables]] covers this distinction.
- `remd` is documented as destructive but does NOT modify the first element in-place — a subtle inconsistency worth remembering.
