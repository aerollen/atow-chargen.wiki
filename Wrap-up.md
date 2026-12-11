# Wrap-up

Wrap-up is the finishing view after the life path. It brings together the character's attribute, skill, and trait XP, shows the requirements left by earlier choices, and offers supported adjustments and optimization.

This page describes the current implementation, not a replacement for the published rules or GM review. Some finishing features remain deferred.

## Opening wrap-up

The **Wrapup** button appears when:

- Stage 0 and all selected later stages are complete.
- No selected stage runs past the character's starting year.
- Birth-phenotype checks report no problems.
- No further eligible Stage 3 or Stage 4 choice fits in the remaining time.

This is not simply a target-XP threshold. Check unfinished choices, unallocated XP, event acceptance, dates, and remaining stage options if the button is absent.

Once opened, **Life Path** and **Wrap-up** tabs switch the main river view. Opening wrap-up does not certify that every prerequisite has been met. The shore remains available for reviewing the character summary.

## Reading the view

The top banner shows **Available XP Pool**. Three collapsible sections contain attribute, skill, and trait rows.

Each row can show:

- The stat name, including parameters such as a subskill.
- Requirements and their originating stage/source.
- XP contributions and their sources.
- The current level and assigned XP; an untrained skill is labelled **Untrained**.
- **−** and **+** controls, enabled only for supported actions.

Rows can also be collapsed to hide their detail. Source breakdowns help distinguish life-path awards, requirement adjustments, ordinary wrap-up purchases, and optimization.

Parameterized stats remain separate instances: one skill/subskill or trait instance is not interchangeable with another. See [Statistic](https://github.com/aerollen/atow-chargen/wiki/Statistic).

## Requirements

Life-path choices can leave stat prerequisites to fulfill at the end. Wrap-up evaluates the collected requirements using the resolved character ledger; unmet entries are marked incomplete.

The **+** control may raise a stat to a required minimum rather than advancing just one level. Its title describes the proposed action and cost. Otherwise it offers the next supported level. Requirements can include alternatives and conditions, so do not assume every visible row must be increased independently.

The controls do not automatically solve every compound requirement, choose a missing parameterized stat, or guarantee every finishing rule is implemented. Review the full requirement summary as well as individual rows. See [Requirement](https://github.com/aerollen/atow-chargen/wiki/Requirement).

## Spending and recovering XP

| Control | Possible action |
| --- | --- |
| **+** | Raise to a minimum/match requirements, or buy the next supported level using available XP. |
| **−** | Undo a supported wrap-up increase, recover excess XP through optimization, or perform a permitted attribute reduction. |
| Disabled control | No supported action is available, the stat is at a limit, funds are insufficient, or a preservation check prevents the change. |

Read the button title: **− is not a general delete button**. Undo and optimization are different operations, and the applicable action depends on the row's current state.

Attribute limits use the character's resolved attribute context, including applicable phenotype/trait effects. Skill increases use character-aware XP thresholds. Traits use their valid catalog levels, which may depend on the referenced skill.

## Optimization

Optimization recovers supported excess XP rather than arbitrarily removing life-path awards. For example, a positive stat with XP between two attained levels may return the excess above its attained level to the pool.

Negative-trait optimization follows signed valid levels: completing a partially acquired negative level can yield pool XP. This is separate from voluntarily buying additional negative traits.

The implementation previews affected ledger values and uses level/requirement-preservation checks when deciding whether optimization is available. Attribute reductions have their own rules; do not interpret all **−** actions as preserving the selected stat's level.

There is no requirement to click optimization on every row, and no general “optimize everything” control is exposed by the current template.

## Resolved totals and the XP pool

The available pool is based on target starting XP minus resolved assigned XP, including committed wrap-up adjustments. It is not necessarily target XP minus a simple sum of the original JSON awards.

Shared resolution handles opposed traits, applicable trait bounds/refunds, and the Language/Illiterate interaction. Skill-cost modifiers can affect levels and purchase costs. Adjustments are previewed through shared ledger logic so these interactions can affect the effective pool cost.

Do not manually add an opposed-trait or overflow refund a second time. See [Experience](https://github.com/aerollen/atow-chargen/wiki/Experience) for raw awards versus resolved state.

## Editing the life path and saving

Switching tabs preserves wrap-up adjustments. Changing earlier choices can invalidate readiness or the wrap-up baseline; review adjustments and requirements again after changing the life path rather than assuming all finishing work survives unchanged.

Use **Save** in the character actions to download the character's JSON, including wrap-up state. **Load** replays the saved choices against the available rules and reports anything that cannot be restored. Wrap-up is not a separate cloud save, printed sheet, or final submission step.

## Known limitations

The deferred work in [BACKLOG.md](https://github.com/aerollen/atow-chargen/blob/master/BACKLOG.md) includes:

- A general picker for new traits during wrap-up, including parameters, restrictions, persistence, and undo.
- Optional negative-trait acquisition as a separate purchase process, with its starting-XP allowance.
- Complete specialty addition/removal costs and preservation of underlying skill/subskill identity and XP.

Existing trait rows and adjustment controls do not imply a complete trait-shopping system. A catalog specialty parameter does not imply that specialty transaction costs are charged.

## Implementation references

- [CharacterComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/character/character.component.ts): readiness, tabs, starting pool, and retained adjustments.
- [WrapUpStepComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/wrap-up-step/wrap-up-step.component.ts): summaries, requirement checks, previews, and adjustment behavior.
- [WrapUpStatRowComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/stages/wrap-up-step/wrap-up-stat-row.component.ts): shared row presentation.
- [experience.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/experience.ts) and [xp.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/xp.ts): shared resolution and progression.

For the broader UI structure, see [Components](https://github.com/aerollen/atow-chargen/wiki/Components). For source and errata conventions, see [Helpful resources](https://github.com/aerollen/atow-chargen/wiki/Helpful-Resources).
