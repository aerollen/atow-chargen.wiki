# Components

This page maps the current Angular UI to its responsibilities. The rule data and engine supply catalog definitions, timeline views, requirements, and XP calculations; components present choices and report the player's selections.

## Application and character layout

- [AppComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/app.component.ts) owns New, Save, and Load. Save downloads JSON; Load validates the file, opens a new character form, replays its choices, and reports anything that could not be restored.
- [CharacterComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/character/character.component.ts) coordinates stages, accumulated tags, resolved XP, requirements, and wrap-up state.
- [VitalsComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/character/vitals/vitals.component.ts) provides character details such as name, starting year/age, target XP, and archetype.

The left summary panel (the **shore**) displays vitals, XP, and requirements. The main area (the **river**) displays the life path, with newer stages above older ones. Component dependencies follow chronological order even though the visual order is reversed.

Once wrap-up is opened, Life Path and Wrap-up tabs share the river. The shore remains available, and summary/action panels can be collapsed.

## Life-path components

| Stage | Component | Responsibility |
| --- | --- | --- |
| 0 — Affiliation | [Stage0Component](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/stage0/stage0.component.ts) | Initial affiliation/subaffiliation, language XP, default awards/requirements, and birth phenotype where available. |
| 1 — Early Childhood | [ModuleStageComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/module-stage/module-stage.component.ts) | Select a life module and any module option; allocate XP and complete the stage's event/affiliation choices. |
| 2 — Late Childhood | Same shared module component | Offers Stage 2 modules using the incoming year, affiliation, and earlier tags. |
| 3 — Higher Education | [Stage3Component](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/stage3/stage3.component.ts) | Select a school and its fields/levels, allocate school and field XP, and account for duration. |
| 4 — Real Life | Same shared module component | Offers Stage 4 modules and handles repeated-module XP rules. |

There are no separate Stage1, Stage2, or Stage4 component classes. Stages 3 and 4 can be added after childhood when available; the character component controls completion, remaining time, adding stages, and removing the latest stage.

Availability comes from the year-specific rule view and prerequisite context. Duration comes from module/school data, including option duration modifiers and until-age cases; do not assume every childhood selection advances time by one hard-coded duration. Repeated Stage 4 modules retain skill awards while excluding repeated attribute/trait awards through the shared filtering helper.

### Shared stage behavior

[StageComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/stage.ts) is an abstract directive base, not a separately rendered life stage. Stages after Stage 0 share:

- Incoming affiliation, birth year, earlier tags, and suggested life-event modifiers.
- Bound/conditional experience and residual prerequisites.
- Optional affiliation change and random life event.
- Completion/change events and an output year for the next stage.

The stage context knows the supplied tags but omits a stat context. This lets unresolved stat prerequisites remain for later fulfillment. See [Requirement](https://github.com/aerollen/atow-chargen/wiki/Requirement).

### Affiliation selection

[NewaffComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/newaff/newaff.component.ts) composes [AffComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/newaff/aff/aff.component.ts) and [SubaffComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/newaff/subaff/subaff.component.ts).

Despite its name, newaff is also used for **initial selection in Stage 0**, not only later affiliation changes. Later stages use it optionally; the stage layer applies the appropriate affiliation-change rules and propagates the resulting affiliation/year.

Stage 0 additionally uses [DefaultExpComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/stage0/default-exp/default-exp.component.ts) and [DefaultReqsComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/stage0/default-reqs/default-reqs.component.ts) to present starting awards and requirements.

### Random life events

[RandomLifeEventComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/random-life-event/random-life-event.component.ts) handles the roll, suggested/custom modifiers, rerolls, acceptance, and allocation of the signed outcome XP.

Dice, outcomes, stage-specific XP, and restricted allocation categories come from rule data. Accepted rolls retain their accepted modifier selections when saved/restored; loading does not reroll the event.

## Experience-selection components

| Component | Responsibility |
| --- | --- |
| [ExpComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/utils/exp/exp.component.ts) | Render fixed awards and delegate Or, Pick, Set, and parameter choices. Its inputs are values (Experience[]) and optional flexible experience. |
| [OrExpComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/utils/or-exp/or-exp.component.ts) | Choose one stat and complete its parameters. |
| [PickExpComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/utils/pick-exp/pick-exp.component.ts) | Make Count selections, each worth Quantity XP; respect option multiplicity. Repeated identical free-text options can render directly as text choices. |
| [SetExpComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/utils/set-exp/set-exp.component.ts) | Divide a signed XP budget into valid allocations, enforcing option caps and tracking completion. |
| [StatChoiceComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/utils/stat-choice/stat-choice.component.ts) | Collect catalog-defined open parameters through option lists or free text. |

There is no separate star component. Explicit Choose/Bind parameter objects replace the old asterisk/exclamation-mark conventions.

Bindings and conditions are applied before entries reach ExpComponent. Child widgets emit AwardChange additions/removals, preventing replaced choices from retaining old awards. The components expose completion state and snapshot/restore methods.

See [Experience](https://github.com/aerollen/atow-chargen/wiki/Experience) for allocation semantics and [Statistic](https://github.com/aerollen/atow-chargen/wiki/Statistic) for parameter domains.

## Wrap-up

[WrapUpStepComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/wrap-up-step/wrap-up-step.component.ts) receives sourced requirements, base awards, adjustments, birth context, and an XP pool. It builds attribute, skill, and trait summaries, evaluates requirements, and handles permitted adjustments/optimization.

[WrapUpStatRowComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/wrap-up-step/wrap-up-stat-row.component.ts) presents the shared stat-row UI and emits adjustment requests; the parent owns the calculation and validation logic. CharacterComponent retains the adjustments when the wrap-up view is recreated.

Adding entirely new traits during wrap-up and complete specialty purchase/removal accounting remain deferred; see [BACKLOG.md](https://github.com/aerollen/atow-chargen/blob/master/BACKLOG.md). Existing summary/adjustment controls do not imply these features are complete.

## Supporting presentation and engine layers

- [RequirementDisplayComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/utils/reqs/requirement-display.component.ts) renders nested requirements, also in the compact shore summary.
- Stat, experience, requirement, citation, and archetype pipes format data for display.
- [RevealScrollDirective](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/character/reveal-scroll.directive.ts) supports revealing newly available sections; [RiverExpColumnAlignDirective](https://github.com/aerollen/atow-chargen/blob/master/src/app/utils/river-exp-column-align.directive.ts) aligns XP columns.
- [RulesService](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/rules.service.ts) provides the bundled rules through the shared Rules API. It replaces the old page's separate Backgrounds/Affiliation timeline-service description.
- The rules engine handles year-specific views, tags, evaluation, catalog identity, and XP resolution. Reuse these helpers rather than duplicating rules in templates.
- [saved.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/character/saved.ts) defines the versioned saved-choice format. Save/load replays stable IDs and parameter selections rather than serializing live Angular components.

When changing a component, check its adjacent specs and the shared engine behavior it calls. Keep presentation changes separate from rule-data and XP-accounting changes where possible.
