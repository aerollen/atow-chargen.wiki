# Rules authoring

Rules are bundled JSON data, interpreted by a shared engine. Prefer extending existing data and helpers over hard-coding setting-specific behavior in components. This workflow edits the repository; a player-facing homebrew upload system is not implemented.

## Where changes belong

All data files below live in [src/rules](https://github.com/aerollen/atow-chargen/blob/master/src/rules).

| File | Contents |
| --- | --- |
| catalog.json | Stat kinds, IDs, labels, parameter domains, progression, trait levels, skill ratings, phenotype rules, and bindings. |
| tags.json | Additional tags, implications, planned tags, and exclusive groups. |
| books.json | Citation source IDs and labels. |
| archetypes.json | Archetype IDs and labels; registration does not itself implement archetype-driven behavior. |
| affiliations.json | Affiliation/subaffiliation timelines, languages, bindings, and affiliation-change XP rules. |
| modules.json | Stage 1/2/4 module timelines, options, costs, durations, and cross-stage offerings. |
| fields.json | Education fields and their skill lists. |
| schools.json | Schools, education levels, eligible fields, durations, and field-skill XP. |
| life-events.json | Dice, outcome table, stage-specific signed XP, restricted allocations, and dated modifiers. |
| defaults.json | Starting awards/requirements, supported years, default vitals, and stage text. |
| schema/ | Generated JSON Schemas; do not hand-edit these as the source of a rule change. |

The authoritative shapes are in [rules-data.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/rules-data.ts) and [catalog.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/catalog.ts). [rules-files.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/rules-files.ts) imports bundled JSON and checks it through RulesParser.

## Recommended workflow

1. Identify the printed rule, applicable printing/errata, and affected years. Separate an official correction from an interpretation or house rule.
2. Find a similar existing entry and reuse its structure. Check [BACKLOG.md](https://github.com/aerollen/atow-chargen/blob/master/BACKLOG.md) before assuming the UI supports a purchase or rule mechanic.
3. For a behavioral correction, first add a focused regression test expressing the expected rule. For new data, test meaningful availability boundaries, prerequisites, and XP outcomes rather than copying JSON into assertions.
4. Add or update stable IDs, definitions, timeline entries, awards, and citations.
5. Regenerate schemas when definitions change, validate/test the data, and review the diff.
6. Exercise the affected life path, wrap-up, and save/load behavior where relevant.

A rule-data edit does not require a new component when an existing stat, requirement, allocation, or timeline shape already expresses it.

## Stable IDs and tags

Use namespaced IDs, not labels or list positions: for example, attribute:strength or module-1:back-woods. Follow nearby naming conventions; tag IDs use lowercase letters/digits and hyphen-separated words around the colon.

Saved characters refer to choice IDs. Renaming or reusing an ID can make an old save unavailable or change its meaning. Prefer changing a Label when only display text changes.

Choices can grant their own entity IDs and additional Tags; the registry derives entity tags from rule data. Add extra tag definitions and implications where needed rather than duplicating all entity IDs manually. Check registry construction in [rules.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/rules.ts) and implication/count behavior in [tags.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/tags/tags.ts).

Implies is transitive. Each grant counts once toward itself and every implied tag, so repeated grants affect counted prerequisites. Exclusive groups describe incompatible tags. Planned marks a referenced tag for content not yet granting it; do not use it to hide accidental spelling errors.

## Timelines

Affiliations, modules, options, fields, and schools use dated events. Events must be in strictly increasing From order.

The following is a hypothetical module for illustrating structure, not a published rule:

```json
{
  "Id":"module-4:example",
  "Stage":4,
  "Timeline":[
    {"From":3000,"Add":{
      "Label":"Example",
      "Cost":100,
      "Duration":2,
      "Experience":[{"Stat":"skill:perception","Quantity":100}]
    }},
    {"From":3050,"Set":{"Label":"Revised Example","Duration":3}},
    {"From":3060,"Remove":true},
    {"From":3070,"Add":{
      "Label":"Example Returns",
      "Cost":100,
      "Duration":2,
      "Experience":[{"Stat":"skill:perception","Quantity":100}]
    }}
  ]
}
```

- Add creates a complete entity, including required properties. The first event must be Add.
- Set replaces the named **top-level properties**, not individual nested keys or array items. Replacing Experience replaces the whole award list.
- Unset removes optional properties, for example `{"From":3055,"Unset":["Prereq"]}`. Do not unset required fields.
- Remove makes the entity unavailable from that year until another complete Add.

Changes apply inclusively at From. Test immediately before and at a boundary; also check removal/reintroduction. See [timeline.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/timeline.ts).

## Awards, prerequisites, and parameters

Use the current namespaced Stat/Params model, not legacy enum objects or asterisk/exclamation-mark conventions.

- [Statistic](https://github.com/aerollen/atow-chargen/wiki/Statistic): parameter domains, Choose, Bind, identity.
- [Experience](https://github.com/aerollen/atow-chargen/wiki/Experience): fixed awards, Or, Pick, Set, limits, conditional XP.
- [Requirement](https://github.com/aerollen/atow-chargen/wiki/Requirement): stat/tag checks, groups, conditionals, and unknown results.

Cost, award Quantity, and Duration describe different things; keep each consistent with the source. Pick awards Quantity per selection; Set divides one budget. Negative Quantity represents an XP loss.

Prereq controls choice eligibility and remaining obligations. Experience.If controls whether an award applies. Stage choice filtering permits unknown stat prerequisites; conditional awards apply only when true. Do not treat these as interchangeable.

Define bindings in the catalog and provide their values through the appropriate choices. Use registered stat/option IDs and required parameters. An unresolved binding does not become a completed XP award.

For citations, use registered Book IDs and printed pages. See [Helpful resources](https://github.com/aerollen/atow-chargen/wiki/helpful-resources) for printing/errata context and the Best Guess placeholder.

## Schemas and checks

Run commands from the repository root:

```sh
npm run rules:schema
npm test -- --watch=false
```

Schema generation writes committed schemas from the data and schema builder. Run it after adding/changing stats, parameter domains, tags, books, archetypes, fields, education levels, or other schema-relevant definitions. Inspect and commit the resulting schema diff alongside the data. **Generation is not a standalone semantic-validation command.**

The script runs TypeScript directly with Node's strip-types support; its documented minimum is Node 22.7. Use a Node version also supported by the project's Angular dependencies.

Validation has several layers:

| Layer | What it checks |
| --- | --- |
| RulesParser / committed schemas | JSON structure, allowed values, and generated reference constraints at load time. |
| [validateRules](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/validate.ts) | Cross-references, catalog/tag consistency, timelines, parents, fields, bindings, and other data relationships. |
| [schema.spec.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/schema.spec.ts) | Bundled data acceptance and generated-schema freshness. |
| [validate.spec.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/validate.spec.ts) | Bundled semantic validation and validator behavior. |
| [bundled-data.spec.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/bundled-data.spec.ts) | Additional consistency/reachability checks over bundled choices and planned tags. |
| Focused engine/component specs | Expected rule behavior and integration affected by the change. |

Editor schema associations are in [.vscode/settings.json](https://github.com/aerollen/atow-chargen/blob/master/.vscode/settings.json). Some associations may need maintenance as files change; use the generated schema for life-events.json, not an obsolete life-event-modifiers.json filename.

If a new data shape is genuinely needed, update its TypeScript types, schema builder, parser/validation coverage, engine behavior, and UI consumers together. Generated schemas are outputs, not substitutes for those changes.

Passing structural validation does not prove a rule is correct or reachable in play. Review source fidelity, dates, prerequisites, XP accounting, and saved-choice compatibility.
