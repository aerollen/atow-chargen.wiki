# Save and load

Save and Load let you download a character's choices as JSON and resume them later. Files are replayed against the application's current rules; they are not frozen copies of the rules or a finished character sheet.

## Saving a character

1. Open the character-action panel if it is collapsed.
2. Select **Save**.
3. Keep the downloaded JSON file somewhere you can find it again.

You can save work in progress; completing the life path or opening wrap-up is not required. The filename comes from the character's name, with punctuation/spacing normalized to dashes. An empty name uses character.json.

Each save starts a browser download. It does not update an account, synchronize to cloud storage, or automatically overwrite the file you previously loaded. Browser download settings determine where files go and how duplicate filenames are handled.

## Loading a character

1. Save any current work you want to keep.
2. Select a JSON file using **Load**.
3. Read any load warnings and check the resulting character before continuing.

A file that passes format validation opens in a **new character form**, replacing the current form. If its JSON or saved-file structure is invalid, the application reports the problem without replacing the current character.

Loading makes the saved choices again in chronological order so each stage sees the year, affiliation, and earlier history it needs. It does not simply insert stored totals into the summary.

## What the file contains

| Data | Saved information |
| --- | --- |
| Vitals | Name, starting year/age, target XP, and optional archetype. |
| Stage 0 | Affiliation/subaffiliation, language selection, XP choices, and optional phenotype. |
| Module stages | Stage number, module/option IDs, XP choices, life event, and optional affiliation change. |
| Education | School, field/level selections, XP choices, life event, and optional affiliation change. |
| XP selections | Option keys, concrete parameter values, Pick selections, and signed Set allocations. |
| Random life events | Unmodified roll, reroll count, acceptance, modifier mode/selections, custom modifiers where present, and allocations. |
| Wrap-up | Sourced stat adjustments when present. |

Accepted life events retain their saved rolls and modifier selections; loading does not reroll them. Wrap-up adjustments are saved, but an open Wrap-up tab is not itself part of the file format. Reopen it when the restored character is eligible.

Presentation state such as collapsed panels/rows is not part of the saved-character schema.

## File format and compatibility

The current envelope uses:

| Field | Value |
| --- | --- |
| format | `atow-chargen/character` |
| version | `1` |

The authoritative structure and validation are in [saved.ts](https://github.com/aerollen/atow-chargen/blob/master/src/app/character/saved.ts). Vitals, Stage 0, and an ordered stages list are required; wrap-up adjustments are optional. Stages are ordered Stage 1, Stage 2, then Stage 3/4 entries, oldest first.

Unknown formats and unsupported versions are rejected rather than silently migrated. Renaming an unrelated JSON file does not turn it into a character save.

Choice identity uses rule IDs and catalog keys rather than display labels or dropdown positions. However, XP-choice groups retain their order within the applicable rule entry. Stable IDs help compatibility, but do not guarantee that a save will replay identically after rule changes.

The file does not embed the complete ruleset, a rules revision hash, or authoritative final XP/level totals. A valid version-1 file can therefore produce different results or warnings when loaded against changed content.

## Warnings and partial restoration

| Situation | What to check |
| --- | --- |
| Invalid JSON, wrong format/version, or malformed structure | Use an original generator save and inspect the reported problem. The current character is retained. |
| A module, affiliation, school, field, option, or parameter is no longer available | Check the year, prerequisites, current rule coverage, and any changes since saving. |
| An earlier stage cannot be completed | Later saved stages may not be restored; repair the earlier stage before continuing. |
| A stage ends after the starting year | Change/remove the stage or adjust the character's age/timeline before wrap-up. |
| A wrap-up adjustment names an invalid stat/parameter | That adjustment is reported and omitted; review the remaining pool and requirements. |

Some choices can be restored even when others fail. A loaded form is not proof of a complete or rules-legal character.

Keep the original file while investigating warnings. Saving the partially restored character produces a new snapshot of what actually loaded; it is not a lossless repair of everything in the original.

## Editing or sharing saves

JSON files can be copied or shared as ordinary files. Include the file and relevant warnings when asking for help, along with the application/source version and expected choices.

Manual edits must satisfy both the saved-file schema and the currently available rules. A structurally valid edit is not a substitute for prerequisite, budget, or GM checks. Changing XP-choice order or IDs can prevent restoration.

The file contains the character name and free-text parameters you entered. Review those fields before sharing it publicly.

## Implementation references

- [AppComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/app.component.ts): downloads, file selection, parsing, form replacement, and warning display.
- [CharacterComponent](https://github.com/aerollen/atow-chargen/blob/master/src/app/chargen/character/character.component.ts): snapshots and chronological stage replay.
- [Saved-character tests](https://github.com/aerollen/atow-chargen/blob/master/src/app/character/saved.spec.ts): format/structure validation.
- [Rules authoring](https://github.com/aerollen/atow-chargen/wiki/Rules-authoring): stable IDs and rule-change compatibility.
- [Wrap-up](https://github.com/aerollen/atow-chargen/wiki/Wrap-up): adjustments, requirements, and finishing limitations.
