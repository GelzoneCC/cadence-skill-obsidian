---
title: SKILL Lists
type: concept
tags: [cadence, skill, lists, lisp]
sources: [cadence_skill_list_function_ref]
created: 2026-04-29
updated: 2026-04-29
---

# SKILL Lists

A SKILL list is an ordered collection of SKILL data objects. As a Lisp dialect, lists are the fundamental data structure in [[entities/cadence-skill]]. A list is a chain of cons cells, where each cell has a `car` (first/head) and a `cdr` (rest/tail).

## Creating Lists

```skill
list(1 2 3)          ; => (1 2 3)
cons('a '(b c))      ; => (a b c)   prepend to front
constar(1 2 3 '(a))  ; => (1 2 3 a) prepend multiple — cleaner than nested cons
ncons('x)            ; => (x)       single-element list
```

`nil` is the empty list. `listp(nil)` returns `t`.

## Accessing Elements

```skill
car('(a b c))        ; => a           first element
cdr('(a b c))        ; => (b c)       rest (always a list)
cadr('(a b c))       ; => b           = car(cdr(...)), 2nd element
caddr('(a b c))      ; => c           3rd element
nth(1 '(a b c))      ; => b           zero-based index
nthelem(2 '(a b c))  ; => b           one-based index
last('(a b c))       ; => (c)         last CELL, not element
lindex('(a b c) 'b)  ; => 2           zero-based position
lindex('(1 4 4) 4 ?all t)  ; => (2 3) all positions
```

**`c[ad]+r` shorthand** — SKILL supports all combinations up to 4 levels:
- `cadr` = 2nd element, `caddr` = 3rd, `cadddr` = 4th
- `cdar` = `cdr` of `car` etc.

## Building Lists Efficiently

| Situation | Use | Why |
|---|---|---|
| Add to front | `cons` | O(1), no copy |
| Add to back (single item) | `tconc` | O(1), pointer manipulation |
| Splice list to back | `lconc` | O(1), pointer manipulation |
| Destructive concat | `nconc` | No copy, but mutates first arg |
| Safe concat | `append` | Copies `l1` — use sparingly for long lists |

**`tconc` pattern** for building a list by appending at the back:
```skill
ptr = tconc(nil 1)    ; create structure
tconc(ptr 2)
tconc(ptr 3)
result = car(ptr)     ; => (1 2 3)
```

**`nconc` danger** — `nconc(x x)` creates a circular structure.

## Removing Elements

| Operation | Function | Semantics |
|---|---|---|
| Non-destructive, `equal` | `remove(x list)` | Returns new list |
| Non-destructive, `eq` | `remq(x list)` | Returns new list |
| Destructive, `equal` | `remd(x list)` | Modifies in-place (caveat: first element not in-place) |
| Destructive, `eq` | `remdq(x list)` | Modifies in-place |
| Remove duplicates | `removeListDuplicates(list)` | Returns new list |

**`remd` caveat**: always reassign — `y = remd("a" y)` — because the first element is not removed in-place.

## Modifying Lists In-Place

```skill
setcar(x 'new)       ; replace first element (same as rplaca)
setcdr(x '(d e))     ; replace tail (same as rplacd)
subst('new 'old list) ; copy with substitution (non-destructive)
```

## Utility

```skill
length('(a b c))     ; => 3   (O(n) for lists)
reverse('(1 2 3))    ; => (3 2 1)  returns copy
copy('(1 2 3))       ; shallow copy of top-level cells
range(1 5)           ; => (1 5)  prefix form of 1:5
```

## Coordinate Aliases

`xCoord` and `yCoord` are aliases for `car` and `cadr` respectively, used when treating a 2-element list as a coordinate:

```skill
pt = 300:400          ; => (300 400)
xCoord(pt)            ; => 300
yCoord(pt)            ; => 400
```

## See Also

- [[concepts/skill-arrays-and-vectors]] — fixed-size indexed collections
- [[concepts/skill-association-tables]] — key-value lookup
- [[concepts/skill-destructive-operations]] — when to use in-place operations
- [[concepts/skill-predicates]] — `listp`, `pairp`, `dtpr`
