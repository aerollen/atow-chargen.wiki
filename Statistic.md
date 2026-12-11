# Statistics

Statistics describe attributes, skills, and traits. The same stat reference is reused in experience awards, requirements, and the character's XP ledger.

## Source of truth

- [catalog.json](https://github.com/aerollen/atow-chargen/blob/master/src/rules/catalog.json) defines stat IDs, labels, parameter domains, progression, and trait levels.
- [catalog.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/catalog.ts) defines `StatRef`, parameter types, and catalog operations.
- [experience.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/experience.ts) resolves player choices into awards.
- [xp.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/xp.ts) handles bindings, XP aggregation, and character-aware skill progression.

## Stat references

A reference has a namespaced `Stat` ID and optional `Params`:

```json
{"Stat":"attribute:strength"}
{"Stat":"skill:archery"}
{"Stat":"trait:wealth"}
{"Stat":"skill:acrobatics","Params":{"subskill":"free-fall"}}
{"Stat":"trait:exceptional-attribute","Params":{"attribute":"attribute:edge"}}
```

The namespace identifies the kind: `attribute`, `skill`, or `trait`. Use IDs, not display labels, in rule data. The catalog supplies labels and parameter formatting.

These references replace the old enum-based `Kind`, `Attribute`, `Skill`, `Trait`, and `Subskill` properties. The old `src/app/utils/common.ts` examples no longer describe the current model.

## Parameters

Parameter definitions come from both the individual stat and its kind. A domain declares one of:

| Domain | Meaning |
| --- | --- |
| `Options` | A closed list of IDs and display labels. Store the option ID. |
| `Open: true` | Free text, such as an Art subskill. |
| `Ref` | A reference to a stat of the specified kind. |
| `Entities: "phenotypes"` | Phenotype identities supplied by the catalog. |

`Required: true` marks a parameter that must be supplied. `Label`, `Prefix`, `Suffix`, and `Hidden` control presentation; hidden values still contribute to identity.

For example, Acrobatics requires a subskill from its closed options; Art requires a free-text subskill. Do not invent parameter names or option values: consult the catalog.

## Concrete values, choices, and bindings

A parameter value is either a concrete string or an explicit instruction:

```json
{"Stat":"skill:art","Params":{"subskill":"Painting"}}
{"Stat":"skill:art","Params":{"subskill":{"Choose":true}}}
{"Stat":"skill:interest","Params":{"subskill":{"Choose":"History of {}"}}}
{"Stat":"skill:protocol","Params":{"subskill":{"Bind":"affiliation"}}}
```

- A string is an option ID, free text, or stat ID, according to its domain.
- `Choose: true` asks the player for a value.
- A string-valued `Choose` inserts the player's text where `{}` appears.
- `Bind` takes its value from the named character-choice binding. For example, an affiliation supplies the affiliation-specific Protocol subskill.

These explicit objects replace the former `*`, `!`, and regular-expression conventions. An omitted required parameter is also presented as an open choice by the experience helpers.

Before an XP award is produced, required parameters must be supplied and choice/binding objects must resolve to strings. Unresolved bindings do not produce a completed award.

## Identity and XP

A ledger entry is identified by the stat ID plus its parameter values. Different subskills and different parameterized trait instances can therefore hold separate XP totals. Use the catalog's key and label operations rather than constructing identities or display text manually.

A stat reference alone does not award XP. Experience entries add `Quantity`:

```json
{"Stat":"attribute:strength","Quantity":100}
```

Requirements add a comparison and a level or XP threshold:

```json
{"Stat":"attribute:strength","Op":">=","Level":3}
```

See [Experience](https://github.com/aerollen/atow-chargen/wiki/Experience) and [Requirement](https://github.com/aerollen/atow-chargen/wiki/Requirement) for the surrounding structures.

Progression is catalog-backed: a kind can use XP per level or a threshold table. Traits can restrict valid signed levels, including skill-dependent levels. Character-aware skill costs also account for applicable learning traits; use the ledger's progression logic rather than assuming one universal conversion.

## Known limitation: skill specialties

Skills inherit the optional `speciality` parameter. Its presence in the data model does **not** mean specialty purchasing is complete: adding/removing specialties currently does not charge XP, and specialties distinguish ledger entries instead of remaining attached to the underlying skill/subskill.

The deferred work in [BACKLOG.md](https://github.com/aerollen/atow-chargen/blob/master/BACKLOG.md) covers 20-XP addition/removal costs, GM approval, one specialty per skill/subskill, preserved underlying XP, and persisted transaction costs.
