# Experience

An `Experience` entry describes a fixed XP award or a choice of where XP goes. Rule data uses these entries for affiliations, life modules, and education. Life-event allocation also uses the shared XP-selection components.

Every entry has a signed `Quantity`. Positive values add XP; negative values take XP away. XP is not the same as a stat's level: progression and applicable modifiers determine the resulting level.

## Source of truth

- [rules-data.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/rules-data.ts): Experience and option-entry types.
- [experience.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/experience.ts): bindings, conditions, option expansion, awards, and resolution.
- [exp.component.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/utils/exp/exp.component.ts): allocation UI.
- [xp.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/xp.ts): XP ledger and character-aware progression.

The examples below illustrate data shapes, not new game rules. See [Statistic](https://github.com/aerollen/atow-chargen/wiki/Statistic) for stat IDs and parameters.

## Four allocation shapes

### Fixed award

```json
{"Stat":"attribute:strength","Quantity":100}
```

Adds 100 XP to Strength. A parameterized stat can still require player input before it becomes an award:

```json
{"Stat":"skill:art","Params":{"subskill":{"Choose":true}},"Quantity":30}
```

### Or: choose one

```json
{
  "Or":[
    {"Stat":"attribute:strength"},
    {"Stat":"attribute:dexterity"}
  ],
  "Quantity":-50
}
```

The player chooses one stat and receives the entire signed Quantity in it. Here, the chosen attribute loses 50 XP. Required parameters must also be completed.

### Pick: choose a fixed number

```json
{
  "Pick":{
    "Count":2,
    "Options":[
      {"Stat":"attribute:strength"},
      {"Stat":"attribute:dexterity"},
      {"Stat":"attribute:reflexes"}
    ]
  },
  "Quantity":25
}
```

The player makes two selections, **each** receiving 25 XP: 50 XP total. An option can be selected as many times as the list contains it; duplicate entries intentionally provide additional uses. Parameter choices are completed for each selection.

### Set: divide a shared budget

```json
{
  "Set":{
    "Options":[
      {"AnyOf":"attribute","Limit":200},
      {"AnyOf":"trait","Limit":200},
      {"AnyOf":"skill","Limit":35}
    ]
  },
  "Quantity":135
}
```

The player divides 135 XP among the offered options. Unlike Pick, Quantity is the **whole budget**, not an award per selection.

For example, 30 XP in one skill, 35 in another, and 70 in an attribute consumes the budget. A selected option's Limit caps its allocation magnitude; without a Limit, the whole pool magnitude is the cap. Negative budgets allocate losses rather than gains.

The UI tracks assigned and remaining XP. Completion requires valid selections and the full budget to be assigned. Selected option entries are unavailable to subsequent rows; duplicate entries can provide additional selections.

## Option lists and limits

Pick and Set accept explicit stat references or `{"AnyOf":"skill"}`-style entries. AnyOf expands to every catalog stat of that kind and carries its optional Limit to the expanded options. Required stat parameters are still selected separately.

Or accepts explicit stat references, not AnyOf entries. Limit is allocation metadata on Pick/Set options; its budget-capping behavior belongs to Set. It does not change Pick's fixed Quantity per selection or define a character-wide maximum.

## Conditional experience

Any of the four shapes may include an `If` requirement:

```json
{
  "Stat":"attribute:strength",
  "Quantity":100,
  "If":{"Tag":"location:inner-sphere"}
}
```

The entry applies only when its requirement evaluates to **true** in the supplied context. False or unknown conditions do not apply. The applicable-entry helper removes the condition before handing the entry to the allocation UI.

Requirements use the current stat/tag model. The [Requirement page](https://github.com/aerollen/atow-chargen/wiki/Requirement) still contains legacy examples pending revision.

## Bindings and completed awards

```json
{
  "Stat":"skill:protocol",
  "Params":{"subskill":{"Bind":"affiliation"}},
  "Quantity":20
}
```

Bindings substitute values supplied by character choices. Choose objects request player input, including templates such as `{"Choose":"History of {}"}`. Omitted required parameters also request a value.

The normal flow is:

1. Resolve available bindings, including those inside conditions and option lists.
2. Evaluate conditions in the caller's context.
3. Expand options and collect selections, parameters, and allocations.
4. Produce concrete awards: Stat, optional string-valued Params, and Quantity.

Unresolved choices, missing required parameters, or unresolved bindings prevent an individual reference from becoming an award. Unknown bindings remain unresolved; they are not silently replaced with text.

The components report changes as `{add: Award[], remove: Award[]}`, allowing earlier choices to be replaced without retaining their previous XP.

## Totals and resolved character state

For entry totals, fixed awards, Or, and Set each count Quantity once; Pick counts Count × Quantity. Filter conditional entries before totaling the applicable list.

Concrete awards aggregate by catalog identity: stat ID plus parameter values. The resolved character state additionally handles opposed traits, trait bounds/refunds, and applicable Language/Illiterate interaction. Use the shared resolution and ledger helpers for displays, prerequisite checks, and pool previews rather than treating raw award sums as the final character state.

Specialty transaction costs and adding new traits during wrap-up remain deferred work; see [BACKLOG.md](https://github.com/aerollen/atow-chargen/blob/master/BACKLOG.md). Allocation support alone does not imply that every purchase restriction is implemented.
