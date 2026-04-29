---
title: SKILL Association Tables
type: concept
tags: [cadence, skill, tables, alists, association]
sources: [cadence_skill_data_structure_ref, cadence_skill_list_function_ref]
created: 2026-04-29
updated: 2026-04-29
---

# SKILL Association Tables

[[entities/cadence-skill]] provides two distinct mechanisms for key-value lookup: **association tables** (`makeTable`) and **association lists** (alists). They are different data structures with different tradeoffs.

## Association Tables (`makeTable`)

Hash-like data structure. Keys can be any SKILL object (integer, string, symbol, etc.).

```skill
myTable = makeTable("atable" 0)   ; name + default value for missing keys
myTable[1]                         ; => 0 (default, key not set)
myTable[1] = "blue"
myTable["two"] = '(r e d)
myTable['three] = 'green

tablep(myTable)                    ; => t
length(myTable)                    ; => 3  (O(1))
```

**Default value**: if no default is specified, accessing a missing key returns `unbound`.

**Same `[]` syntax as arrays**, but any value is a valid key — not just integers.

### `append` with Tables

`append(table alist)` adds key/value pairs from an association list to an existing table (mutates the table):

```skill
append(myTable '((b 2) (c 3)))
```

### Removing from Tables

```skill
remove("two" myTable)   ; removes key "two", returns its value
```

## Association Lists (alists)

A plain SKILL list of lists: `((key1 val1) (key2 val2) ...)`. Searched linearly.

```skill
e = '((a 1) (b 2) (c 3))
assq('a e)               ; => (a 1)   uses eq
assoc('a e)              ; => (a 1)   uses equal
assv(5 '((2 3) (5 7)))   ; => (5 7)   uses eqv
```

Returns the **entire matching sublist**, not just the value. Returns `nil` if not found.

### Comparison: `assq` vs `assoc` vs `assv`

| Function | Comparison | Use when |
|---|---|---|
| `assq` | `eq` (pointer identity) | Keys are symbols or the exact same object |
| `assoc` | `equal` (structural equality) | Keys are strings, numbers, or lists |
| `assv` | `eqv` (value equality for atoms) | Keys are numbers or characters |

## Tables vs Alists

| Feature | `makeTable` | alist |
|---|---|---|
| Lookup | O(1) hash | O(n) linear scan |
| Key type | Any | Any |
| Built-in | Yes | Uses plain lists |
| Mutable | Yes | Yes (with destructive ops) |
| Best for | Many entries, frequent lookup | Small, simple mappings |

## See Also

- [[concepts/skill-lists]] — alists are built on lists
- [[concepts/skill-arrays-and-vectors]] — `[]` syntax shared with arrays
- [[concepts/skill-predicates]] — `tablep`
