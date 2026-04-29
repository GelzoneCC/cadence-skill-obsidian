---
title: Cadence SKILL Data Structures Reference
type: source
tags: [cadence, skill, data-structures, reference]
sources: [cadence_skill_data_structure_ref]
created: 2026-04-29
updated: 2026-04-29
---

# Cadence SKILL Data Structures Reference

Official reference for SKILL functions covering arrays, vectors, tables, structs, and related utilities.

## Functions Covered

| Function | Category | Summary |
|---|---|---|
| `declare(s[n])` | Array | Declare an array of n elements, all initialized to `unbound` |
| `arrayp(v)` | Array | Predicate: is v an array? |
| `arrayref(coll idx)` | Array | Get element at index; same as `a[i]` syntax |
| `setarray(arr idx val)` | Array | Set element at index; same as `a[i] = v` syntax |
| `makeVector(size [init])` | Array | Create array initialized to `init` (default `unbound`) |
| `vector(v...)` | Array | Create array from explicit values, like `list` but for arrays |
| `vectorp(v)` | Array | Predicate: identical to `arrayp` |
| `makeTable(name [default])` | Table | Create association table; default value returned for missing keys |
| `tablep(v)` | Table | Predicate: is v an association table? |
| `assoc(key alist)` | Table | Find list in alist by key using `equal` |
| `assq(key alist)` | Table | Find list in alist by key using `eq` |
| `assv(key alist)` | Table | Find list in alist by key using `eqv` |
| `defstruct(name slot...)` | Struct | Define a named struct; generates `make_<name>` and `copy_<name>` |
| `defstructp(obj [name])` | Struct | Predicate: is obj an instance of defstruct (optionally named)? |
| `defprop(sym val name)` | Symbol | Add a named property to a symbol (no evaluation of args) |
| `defvar(name [val])` | Variable | Define a variable with optional initial value |
| `type(obj)` | Type | Return symbol naming the type of obj |
| `typep(obj)` | Type | Identical to `type` |

## Key Design Points

**Array indexing is zero-based.** `a[0]` is the first element. Out-of-bounds access is checked at runtime.

**Arrays are reference types.** Assigning `b = a` makes both names point to the same array — values are not copied.

**Tables use `[]` syntax** like arrays but accept any key type (not just integers):
```skill
myTable["two"] = '(r e d)
myTable['three] = 'green
```

**`defstruct` structs behave like disembodied property lists.** New slots can be added dynamically at runtime, but statically declared slots are faster. Access slots with `->`:
```skill
defstruct(myStruct slot1 slot2 slot3)
s = make_myStruct(?slot1 "one" ?slot2 "two" ?slot3 "three")
s->slot1       ; => "one"
s->slot1 = "new"
s->?           ; => (slot3 slot2 slot1)  list of slot names
s->??          ; => (slot3 "three" ...)  property list
```

**`assoc` family searches association lists** (list of lists) not tables. Use `makeTable` for hash-like lookup; use `assoc/assq/assv` for alist-style lookup in a plain list.

## Cross-references

- [[concepts/skill-arrays-and-vectors]] — deep dive on arrays
- [[concepts/skill-association-tables]] — tables and alists
- [[concepts/skill-structs]] — struct pattern
- [[concepts/skill-predicates]] — the `p`-suffix predicate convention
