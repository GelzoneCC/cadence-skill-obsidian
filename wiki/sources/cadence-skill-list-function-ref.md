---
title: Cadence SKILL List Functions Reference
type: source
tags: [cadence, skill, lists, reference]
sources: [cadence_skill_list_function_ref]
created: 2026-04-29
updated: 2026-04-29
---

# Cadence SKILL List Functions Reference

Official reference for SKILL list functions. Lists are the central data structure of SKILL (a Lisp dialect), so this is one of the most important function groups.

## Functions Covered

### Construction
| Function | Summary |
|---|---|
| `list(a b ...)` | Create a list from arguments |
| `cons(elem list)` | Prepend element to list |
| `constar(a... list)` | Prepend multiple elements; cleaner multi-arg alternative to nested `cons` |
| `xcons(list elem)` | Like `cons` but arguments reversed |
| `ncons(elem)` | Equivalent to `cons(elem nil)` — single-element list |
| `copy(list)` | Shallow copy of top-level list cells |
| `range(n1 n2)` | Prefix form of `:` operator; returns `(n1 n2)` |

### Access
| Function | Summary |
|---|---|
| `car(list)` | First element |
| `cdr(list)` | Tail (all but first) |
| `caar`, `cadr`, `caddr`, `cddr`, ... | Composed car/cdr operations up to 4 levels deep |
| `nth(idx list)` | Zero-based indexed access; `nth(0 l)` = `car(l)` |
| `nthelem(idx list)` | One-based indexed access; `nthelem(1 l)` = `car(l)` |
| `nthcdr(n list)` | Apply `cdr` n times; negative n returns `cons(nil list)` |
| `last(list)` | Last list *cell* (not element) — returns a list |
| `xCoord(list)` | Alias for `car` — used for coordinate pairs |
| `yCoord(list)` | Alias for `cadr` — used for coordinate pairs |
| `lindex(list elem [?all t])` | Return zero-based index of elem; `?all t` returns list of all indices |

### Concatenation & Building
| Function | Summary |
|---|---|
| `append(l1 l2)` | Concatenate by duplicating `l1` — slow for long lists |
| `append1(list elem)` | Add element to end — also slow (duplicates entire list) |
| `nconc(l1 l2...)` | Destructive append — modifies `l1`'s cdr; no copy, faster than `append` |
| `tconc(ptr elem)` | Efficient tail-append using tconc structure; `ptr=nil` creates new structure |
| `lconc(ptr list)` | Efficient tail-splice of a list using tconc structure |

### Predicates
| Function | Summary |
|---|---|
| `listp(v)` | Is v a list? Note: `listp(nil)` returns `t` |
| `pairp(v)` | Is v a non-empty list (cons cell)? Equivalent to `dtpr` |
| `dtpr(v)` | Is v a non-empty list? Equivalent to `pairp` |
| `tailp(l1 l2)` | Does l1 appear as a tail of l2 (uses `eq`)? |
| `length(v)` | Length of list, array, table, or string |

### Removal (Non-destructive)
| Function | Summary |
|---|---|
| `remove(x list)` | Copy of list with all `equal` matches removed |
| `remq(x list)` | Copy of list with all `eq` matches removed |
| `removeListDuplicates(list)` | New list with duplicates removed |

### Removal (Destructive)
| Function | Summary |
|---|---|
| `remd(x list)` | Remove all `equal` matches in-place; caveat: first element is NOT removed in-place |
| `remdq(x list)` | Remove all `eq` matches in-place |

### Modification (Destructive)
| Function | Summary |
|---|---|
| `rplaca(list val)` | Replace `car` — same as `setcar` |
| `rplacd(list list2)` | Replace `cdr` — same as `setcdr` |
| `setcar(list val)` | Replace first element in-place |
| `setcdr(list list2)` | Replace tail in-place |
| `subst(new old list)` | Return copy with all `equal` occurrences of `old` replaced by `new` |

### Utility
| Function | Summary |
|---|---|
| `reverse(list)` | Return reversed copy |
| `length(v)` | Works on list, array, table, or string |

## Key Design Points

**`cons` builds from the front; `tconc`/`lconc` build from the back.** For constructing a list incrementally, use `tconc` (much faster than `append`/`append1`). Use `cons` when you can build in reverse and then `reverse` at the end.

**`remd` has a first-element caveat.** The first element is NOT removed in-place — always assign the result back: `y = remd("a" y)`.

**`nconc` can form infinite structures.** If you call `nconc(x x)`, you create a cycle. Use with care.

**`caar`/`cadr`/`caddr` shorthand.** SKILL supports all combinations up to 4 levels: `cadr(l)` = `car(cdr(l))` = second element. `caddr(l)` = third element.

**`length` is polymorphic** — works on list, array, string, and table. List length is O(n); array and table length are O(1).

**`listp(nil)` is `t`.** Nil is the empty list in SKILL.

**`xCoord`/`yCoord`** are domain aliases for `car`/`cadr` used when treating a 2-element list as a coordinate pair `(x y)`.

## Performance Guide

| Goal | Recommended | Avoid |
|---|---|---|
| Add to front | `cons` | — |
| Add to back, one item | `tconc` | `append1` (slow) |
| Add to back, a list | `lconc` | `append` (slow) |
| Concat two lists | `nconc` (destructive) or `append` | — |
| Remove, keep original | `remove` / `remq` | — |
| Remove, modify in-place | `remd` / `remdq` | — |

## Cross-references

- [[concepts/skill-lists]] — synthesis of list patterns
- [[concepts/skill-destructive-operations]] — when to use destructive variants
- [[concepts/skill-predicates]] — the `p`-suffix convention
- [[concepts/skill-association-tables]] — `assoc/assq/assv` for alist lookup
