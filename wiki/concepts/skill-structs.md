---
title: SKILL Structs (defstruct)
type: concept
tags: [cadence, skill, structs, defstruct]
sources: [cadence_skill_data_structure_ref]
created: 2026-04-29
updated: 2026-04-29
---

# SKILL Structs (defstruct)

`defstruct` creates named structures — the [[entities/cadence-skill]] equivalent of C structs. Structs are collections of named slots grouped under a single name.

## Defining and Instantiating

```skill
defstruct(myStruct slot1 slot2 slot3)   ; => t

; Constructor is auto-generated as make_<name>
s = make_myStruct(?slot1 "one" ?slot2 "two" ?slot3 "three")
```

Arguments to the constructor are keyword arguments — `?slotName value`.

## Accessing and Modifying Slots

```skill
s->slot1             ; => "one"       read a slot
s->slot1 = "new"     ; => "new"       write a slot
s->?                 ; => (slot3 slot2 slot1)   list of slot names
s->??                ; => (slot3 "three" slot2 "two" slot1 "new")  property list
```

## Copying Structs

`defstruct` auto-generates `copy_<name>`:

```skill
s2 = copy_myStruct(s)   ; creates a new struct with the same slot values
```

**Shallow copy**: if a slot contains a struct or list, the inner object is still shared. Use `copy_<name>` before inserting a struct into another struct if sharing is not desired.

## Dynamic Slots

Structs behave like disembodied property lists — new slots can be added at any time:

```skill
s->newSlot = "dynamic"   ; valid — but slower than static slots
```

Static (declared) slots are faster both in access time and memory.

## Predicate

```skill
defstructp(s)             ; => t   (is it any defstruct?)
defstructp(s 'myStruct)   ; => t   (is it specifically myStruct?)
defstructp("hello")       ; => nil
```

## Compared to Other Types

| Type | Access | Named slots | Ordered | Dynamic |
|---|---|---|---|---|
| `defstruct` | `->slot` | Yes | No | Yes (slow) |
| Association table | `t[key]` | No (keys) | No | Yes |
| List | `car`/`nth` | No | Yes | Yes |
| Array | `a[i]` | No | Yes | No (fixed size) |

## See Also

- [[concepts/skill-association-tables]] — disembodied property lists share behavior with structs
- [[concepts/skill-predicates]] — `defstructp`
