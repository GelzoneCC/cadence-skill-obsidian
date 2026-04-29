---
title: SKILL Arrays and Vectors
type: concept
tags: [cadence, skill, arrays, vectors]
sources: [cadence_skill_data_structure_ref]
created: 2026-04-29
updated: 2026-04-29
---

# SKILL Arrays and Vectors

Arrays in [[entities/cadence-skill]] are fixed-size, zero-indexed collections. "Vector" is a synonym — `vectorp` is identical to `arrayp`.

## Creating Arrays

```skill
declare(a[10])           ; declare array of 10 elements, all unbound
makeVector(3 0)          ; array of 3 elements, each initialized to 0
vector(1 2 3 4)          ; array from explicit values (like list, but for arrays)
```

**`declare` is a syntax form** (not a regular function) — there must be no whitespace between the name and `[`.

## Reading and Writing

```skill
a[0] = 1                 ; set element 0 (sugar for setarray)
a[2]                     ; read element 2 (sugar for arrayref)
arrayref(a 2)            ; explicit form
setarray(a 0 5)          ; explicit form
```

**Zero-based indexing.** First element is `a[0]`, last is `a[n-1]`. Out-of-bounds access raises a runtime error.

## Arrays Are Reference Types

```skill
declare(a[3])
a[0] = 42
b = a                    ; b points to the same array — NOT a copy
b[0]                     ; => 42
```

To create nested/2D array structures, store arrays in array elements:
```skill
declare(d[2])
d[0] = a                 ; d[0] is array a
d[0][2]                  ; accesses a[2]
```

## Predicates

```skill
arrayp(a)                ; => t
vectorp(a)               ; => t  (identical to arrayp)
arrayp('x)               ; => nil  (symbol, not array)
length(a)                ; O(1), unlike list length
```

## Arrays vs Lists vs Tables

| Feature | Array | List | Table |
|---|---|---|---|
| Index type | Integer (0-based) | — (use `nth`) | Any SKILL value |
| Size | Fixed at creation | Dynamic | Dynamic |
| `length()` | O(1) | O(n) | O(1) |
| Access | `a[i]`, O(1) | `nth(i l)`, O(n) | `t[key]`, O(1) |
| Homogeneous | No — any type | No | No |

## See Also

- [[concepts/skill-association-tables]] — key-value collections with arbitrary key types
- [[concepts/skill-lists]] — ordered dynamic collections
- [[concepts/skill-predicates]] — `arrayp`, `vectorp`
