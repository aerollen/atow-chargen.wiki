# A Time of War Character Generator

A browser-based life-path character generator for *BattleTech: A Time of War*. The project is under development; rule coverage and character-finishing features are not complete.

**[Open the character generator](https://aerollen.github.io/atow-chargen/)** · [Source code](https://github.com/aerollen/atow-chargen) · [Report a problem](https://github.com/aerollen/atow-chargen/issues)

New here? You don't need to be a developer to help. [Report bugs, incorrect rules, or missing content](https://github.com/aerollen/atow-chargen/issues), or [join GitHub Discussions](https://github.com/aerollen/atow-chargen/discussions) to ask questions, share ideas, and talk about your experience with the generator.

This wiki describes the current source implementation. The hosted application may lag behind source changes until the next deployment.

## Getting started

1. Select **New** to open a character.
2. Set the character's name, starting year/age, target experience, birth year, and optional archetype in the summary panel.
3. Complete Stage 0, then childhood stages. Fill in parameter choices and allocate each XP budget.
4. Accept each random life-event outcome and allocate its signed XP. Suggested/custom modifiers and rerolls are available.
5. Add available education or real-life stages that fit before the starting year.
6. Open **Wrapup** when offered to review requirements, optimize XP, and make permitted adjustments.
7. Use **Save** to download the character's choices as JSON; **Load** restores a saved file.

Birth year and stage dates matter: affiliations, subaffiliations, modules, and schools are drawn from year-specific rule data. Earlier changes can alter later choices.

## Layout: shore and river

The left summary panel is the **shore**: vitals, aggregate XP, and requirements. The larger main area is the **river**: life-path choices appear with the newest stage above earlier stages.

After opening wrap-up, **Life Path** and **Wrap-up** tabs switch the river view. Summary and character-action panels can be collapsed.

## Character creation stages

| Stage | What happens |
| --- | --- |
| **0 — Introduction / Affiliation** | Choose an affiliation/subaffiliation and language; receive default awards and requirements. Birth phenotype choices appear where available. |
| **1 — Early Childhood** | Choose a module and any option, allocate XP, resolve a random life event, and optionally change affiliation. |
| **2 — Late Childhood** | Continue the life path with the same kinds of choices, using the character's updated context. |
| **3 — Higher Education** | Optional, repeatable school/field selections, subject to prerequisites and available time. |
| **4 — Real Life** | Optional, repeatable life modules, subject to available time and repeated-module award rules. |

Stages 3 and 4 are offered only when an eligible choice fits. Wrapup becomes available after the selected stages are complete, no selected stage overruns the starting year, birth-context checks pass, and no further eligible Stage 3/4 choice fits.

Module prerequisites can leave stat requirements to satisfy during finishing. A selectable option is not a guarantee that the finished character already meets every requirement.

## Current coverage and features

The bundled affiliation data currently includes:

- Capellan Confederation
- Draconis Combine
- Federated Suns

This list is not a claim of complete coverage for every era, sourcebook, or subaffiliation. The selectable choices for a particular year are the practical guide to currently available content.

Implemented systems include year-aware life paths, education and fields, affiliation changes, parameterized statistics, random life events, aggregate XP/requirements, birth-phenotype handling, and wrap-up summaries/adjustments.

Wrap-up uses resolved character XP, including opposed-trait handling and applicable progression rules. Its controls are not a substitute for checking remaining requirements and rules with the GM.

## Saving and loading

Save downloads a versioned JSON file containing choices, parameter values, life-event rolls, and wrap-up state. Load validates the file and replays choices against the available rules without rerolling accepted events.

If a saved choice is no longer available or cannot be restored, the application reports it. Review load warnings and the resulting character. Saving is an explicit file download, not an account-based cloud-save feature.

## Known limitations and planned work

- **New traits during wrap-up:** a general picker, purchase restrictions, persistence/undo, and the separate negative-trait allowance remain deferred.
- **Skill specialties:** represented in the catalog, but purchase/removal XP costs and attachment to the underlying skill/subskill are not complete.
- **Archetypes:** a selection is stored, but do not assume it currently filters all stage choices or changes random life-event results.
- **Rule coverage:** additional affiliations and source material remain to be implemented.

See [BACKLOG.md](https://github.com/aerollen/atow-chargen/blob/master/BACKLOG.md) for the specific deferred work. Longer-term ideas in the [README](https://github.com/aerollen/atow-chargen/blob/master/README.md) include homebrew support, planetary context, identities/titles, narrative timelines, and in-universe character documents; these are goals, not current features.

## Wiki guide

| Page | Purpose |
| --- | --- |
| [Save and load](https://github.com/aerollen/atow-chargen/wiki/Save-and-Load) | JSON downloads, restoration, compatibility, and warnings. |
| [Wrap-up](https://github.com/aerollen/atow-chargen/wiki/Wrap-up) | Finishing requirements, XP adjustments, optimization, and limitations. |
| [Troubleshooting](https://github.com/aerollen/atow-chargen/wiki/Troubleshooting) | Common workflow, XP, save/load, and development questions. |
| [Development](https://github.com/aerollen/atow-chargen/wiki/Development) | Setup, tests, builds, CI, and deployment tooling. |
| [Rules authoring](https://github.com/aerollen/atow-chargen/wiki/Rules-authoring) | Editing rule JSON, timelines, schemas, and validation. |
| [Statistic](https://github.com/aerollen/atow-chargen/wiki/Statistic) | Stat IDs, catalog parameters, choices/bindings, and XP identity. |
| [Experience](https://github.com/aerollen/atow-chargen/wiki/Experience) | Fixed awards and Or/Pick/Set allocations. |
| [Requirement](https://github.com/aerollen/atow-chargen/wiki/Requirement) | Stat/tag checks, logical groups, and deferred prerequisites. |
| [Components](https://github.com/aerollen/atow-chargen/wiki/Components) | Current Angular UI and its relationship to the rules engine. |
| [Helpful resources](https://github.com/aerollen/atow-chargen/wiki/helpful-resources) | Books, errata, and community references. |

## Contributor skills

- [Rules audit](Rules-audit-skill) — investigate a finding and verify corrections.
- [Run the app](Run-app-skill) — smoke-test the character workflow in Chromium.

## Feedback and rule sources

Please report program bugs, incorrect rule values, missing content, or documentation problems through [GitHub issues](https://github.com/aerollen/atow-chargen/issues). Include the relevant year, choices, observed/expected behavior, and book/page or errata reference when applicable. A [BattleTech forum discussion](https://www.battletech.com/forums/index.php/topic,92119.0.html) is also available.

The aim is to follow the published rules, with citations in the rule data. Citation support does not mean every rule is implemented or every interpretation is settled.

This is a fan project. If rights holders have concerns about included material, please raise an issue so they can be addressed.
