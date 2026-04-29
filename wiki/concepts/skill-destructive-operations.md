---
title: SKILL Destructive Operations
type: concept
tags: [cadence, skill, destructive, mutation, side-effects]
sources: [cadence_skill_data_structure_ref, cadence_skill_list_function_ref]
created: 2026-04-29
updated: 2026-04-29
---

# SKILL Destructive Operations

In [[entities/cadence-skill]], "destructive" means the operation modifies the original data structure in place. Any other variable pointing to the same structure will see the change. This is a common source of subtle bugs.

## Destructive vs Non-Destructive Pairs

| Operation | Non-destructive (safe) | Destructive (fast, shared) |
|---|---|---|
| Remove by `equal` | `remove(x list)` | `remd(x list)` |
| Remove by `eq` | `remq(x list)` | `remdq(x list)` |
| Concat lists | `append(l1 l2)` | `nconc(l1 l2)` |
| Replace `car` | — | `setcar` / `rplaca` |
| Replace `cdr` | — | `setcdr` / `rplacd` |
| Substitute | `subst(new old list)` | — |

## `remd` First-Element Caveat

`remd` does NOT remove the first element in-place. Always reassign:

```skill
; WRONG — original y is unchanged if 'a is the first element
remd('a y)

; CORRECT
y = remd('a y)
```

## `nconc` Cycle Risk

`nconc` modifies the `cdr` of the last cell of its first argument to point to the second argument. Calling `nconc(x x)` creates an infinite circular list:

```skill
x = '(a b c)
nconc(x '(d))     ; x is now (a b c d)
nconc(x x)        ; DANGER: creates (a b c d a b c d ...) infinite cycle
```

## `tconc` / `lconc` — Efficient Back-Append

These use a special "tconc structure" — a list cell whose `car` is the list under construction and whose `cdr` is the last cell (for O(1) appending):

```skill
ptr = tconc(nil 1)      ; create, ptr = ((1) 1)
tconc(ptr 2)            ; ptr = ((1 2) 2)
lconc(ptr '(3 4))       ; splice a list, ptr = ((1 2 3 4) 4)
result = car(ptr)       ; => (1 2 3 4)
```

**Always extract the result with `car(ptr)`** before using the list.

## Array and Table Mutations

Array and table writes (`a[i] = v`, `setarray`) are always in-place. Since arrays are reference types, all aliases see the change:

```skill
declare(a[3])
b = a
a[0] = 99
b[0]     ; => 99  — b sees the change
```

## Struct Slot Writes

`s->slot = val` is always in-place. All references to `s` see the new value. Use `copy_<name>(s)` first if you need an independent copy.

## See Also

- [[concepts/skill-lists]] — full list operation reference
- [[concepts/skill-arrays-and-vectors]] — arrays as reference types
- [[concepts/skill-structs]] — struct copying
