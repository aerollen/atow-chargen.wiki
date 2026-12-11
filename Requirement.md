# Requirements

A Requirement describes a condition on a character's statistics or tags. Choice data uses `Prereq`; an [Experience](https://github.com/aerollen/atow-chargen/wiki/Experience) entry can use `If` to make its award conditional.

## Source of truth

- [rules-data.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/rules-data.ts): requirement types.
- [evaluate.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/evaluate.ts): evaluation and simplification.
- [tags.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/tags/tags.ts): tag implications and counts.
- [stage.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/stage.ts): choice filtering and deferred prerequisites.

Examples illustrate data shapes, not additional game rules. Use catalog IDs and parameters as described in [Statistic](https://github.com/aerollen/atow-chargen/wiki/Statistic).

## Stat requirements

### Level or XP comparison

```json
{"Stat":"attribute:willpower","Op":">=","Level":3}
{"Stat":"trait:connections","Op":">=","Exp":150}
```

Use one of `>`, `>=`, `<`, `<=`, or `=`, paired with either Level or Exp. Level uses the character-aware progression logic; Exp compares assigned XP directly.

Parameters narrow the stat instances being checked. A Choose parameter matches any value. If several instances match, a comparison succeeds when **any one** satisfies it; their XP is not automatically added together. With a stat context, a missing stat is compared as 0 XP, converted through progression for a Level check.

### Presence

```json
{"Stat":"trait:wealth","Present":true}
```

Present tests whether the supplied stat totals contain a matching instance. It is not shorthand for a positive level or positive XP. Use false to require absence.

### Sum of levels

```json
{
  "Sum":[{"Stat":"attribute:strength"},{"Stat":"attribute:willpower"}],
  "Op":">=",
  "Level":6
}
```

Sum adds the level for each listed reference. If a reference matches several instances, it contributes the highest matching level. This sums levels, not XP.

## Tags and character history

```json
{"Tag":"location:inner-sphere"}
{"Tag":"location:inner-sphere","Count":2}
```

Tags represent affiliations, module choices, fields, and other rule-defined facts. Use IDs from the rule data rather than display names or old ad hoc properties such as IsClanner, Stage/Name, Field, or Affiliation.

Count defaults to 1. Each granted tag counts once toward itself and each tag it transitively implies. A repeated grant can therefore satisfy a counted requirement; this is a count of grants/implications, not necessarily distinct choices.

Whether a tag means origin, current affiliation, or accumulated history depends on its definition and the tags supplied by the caller. The evaluator does not infer chronology from a label.

## Logical groups

### All, at least N, and not

```json
{"And":[
  {"Stat":"attribute:willpower","Op":">=","Level":3},
  {"Tag":"location:inner-sphere"}
]}
{"Or":[
  {"Stat":"attribute:strength","Op":">=","Level":3},
  {"Stat":"attribute:dexterity","Op":">=","Level":3},
  {"Stat":"attribute:reflexes","Op":">=","Level":3}
],"Count":2}
{"Not":{"Tag":"location:inner-sphere"}}
```

- And requires every child.
- Or requires at least Count children; Count defaults to 1. It must be an integer from 1 through the number of children. This is not exclusive-or.
- Not negates one child.
- Groups can nest. An empty And is true.

### Conditional requirements

```json
{
  "If":[{"Tag":"location:inner-sphere"}],
  "Then":[{"Stat":"attribute:willpower","Op":">=","Level":3}],
  "Else":[{"Stat":"attribute:strength","Op":">=","Level":3}]
}
```

If, Then, and optional Else each contain an array interpreted as And. A true condition selects Then; a false condition selects Else. An omitted Else is satisfied.

This is different from an Experience entry's If: there, If holds one Requirement and controls whether an XP entry applies.

## True, false, and unknown

Evaluation returns true, false, or undefined (unknown). Unknown is intentional: an unfinished character may not supply enough information yet.

The context supplies:

- A tag registry and the tags granted so far.
- A known set of decided tags/namespaces, or `"all"`.
- Optionally, a stat catalog, matching XP totals, and a level resolver.

A held tag with enough grants is true. An insufficient count is false only when that tag or its namespace is known; otherwise it is unknown. Stat checks are unknown without a stat context.

And is false if any child is false; otherwise an unknown child makes it unknown. Or is true once enough children are true, false when even all unknown children could not reach Count, and unknown otherwise. Not preserves unknown. With an unknown If condition, equal Then/Else results can still decide the requirement; otherwise it remains unknown.

## Prerequisites during character creation

The shared choice filter excludes a prerequisite only when it evaluates to **false**. Unknown requirements can remain selectable, allowing stat prerequisites to be met later. This differs from conditional XP, which applies only when its condition evaluates to true.

The stage helper binds parameters and computes the residual prerequisite: already-decided portions are simplified, leaving what still needs to be met. Final character requirements retain their originating stage, and wrap-up evaluates them against the resolved ledger.

The helpers have different purposes:

- residual simplifies everything the supplied context decides.
- decideConditions selects decided conditional branches without discarding ordinary stat requirements.
- isSatisfied recognizes the satisfied sentinel `{"And":[]}`; it does not evaluate an arbitrary requirement.

## Strict and bindings

Any requirement node may carry `Strict: true`. Its declared meaning is that the requirement must still hold at the end of character creation, not only when chosen. It is metadata for requirement handling, **not** a comparison operator: evaluate itself does not branch on Strict. Do not assume it independently changes choice visibility or evaluation timing.

Stat parameters inside requirements may use Bind objects. The binding helper traverses groups, conditional branches, and Sum references before evaluation. Supply the character-choice bindings explicitly; the evaluator does not resolve them by itself.

## Display and validation

The requirement display flattens top-level And groups, removes repeated/redundant compatible stat bounds, and sorts stat requirements by kind and label. This presentation is separate from evaluation.

Use the generated rule schemas and rule-data validation when authoring requirements. They check structure and references; a syntactically valid requirement is not proof that the bundled choices can satisfy it.
