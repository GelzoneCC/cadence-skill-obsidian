---
title: SKILL Predicate Functions
type: concept
tags: [cadence, skill, predicates, type-checking]
sources: [cadence_skill_data_structure_ref, cadence_skill_list_function_ref]
created: 2026-04-29
updated: 2026-04-29
---

# SKILL Predicate Functions

In [[entities/cadence-skill]], predicate functions return `t` (true) or `nil` (false). By convention, predicates end with the suffix `p`. The `type`/`typep` functions return a type symbol instead of `t`/`nil`.

## Type Predicates

| Function | Returns `t` when... |
|---|---|
| `arrayp(v)` | v is an array |
| `vectorp(v)` | v is a vector — **identical to `arrayp`** |
| `tablep(v)` | v is an association table |
| `listp(v)` | v is a list — note: `listp(nil)` → `t` |
| `pairp(v)` | v is a non-empty list (cons cell) — same as `dtpr` |
| `dtpr(v)` | v is a non-empty list — same as `pairp` |
| `defstructp(v)` | v is any defstruct instance |
| `defstructp(v 'name)` | v is an instance of the named defstruct |

## List Structural Predicates

| Function | Returns |
|---|---|
| `tailp(l1 l2)` | `l1` if l1 is a tail of l2 (uses `eq`), else `nil` |

## Type Inspection

```skill
type('foo)      ; => symbol
type("foo")     ; => string
type(12)        ; => fixnum
type(1.2)       ; => flonum
```

`type` and `typep` are **identical** — both return a symbol naming the type.

## `listp` vs `pairp` vs `dtpr`

The distinction matters:

```skill
listp(nil)           ; => t   — nil IS the empty list
pairp(nil)           ; => nil — nil is NOT a cons cell (non-empty list)
dtpr(nil)            ; => nil — same as pairp

listp('(1 2))        ; => t
pairp('(1 2))        ; => t
```

Use `listp` when `nil` is a valid list. Use `pairp`/`dtpr` when you need to confirm the list is non-empty.

## `arrayp` vs `vectorp`

These are completely equivalent — same predicate, two names. Prefer `arrayp` for arrays created with `declare`/`makeVector`, `vectorp` for arrays created with `vector()` — but functionally interchangeable.

## See Also

- [[concepts/skill-lists]] — `listp`, `pairp`, `dtpr`
- [[concepts/skill-arrays-and-vectors]] — `arrayp`, `vectorp`
- [[concepts/skill-association-tables]] — `tablep`
- [[concepts/skill-structs]] — `defstructp`
