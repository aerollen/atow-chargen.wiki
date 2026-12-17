Use **rules-audit** to compare character-generation behavior with source evidence. Start with a finding ID or a specific player choice.

> Use rules-audit to investigate M20. Check which Fields qualify for Clan Warrior Washout and report any unresolved classifications before changing code.

## Trace a finding

1. Read the [handoff](https://github.com/aerollen/atow-chargen/blob/master/RULES-HANDOFF.md) for current scope, then check the finding and coverage in the audit and source inventory. Historical findings may already be fixed.
2. Locate the passage in the [transcripts](https://github.com/BobRollenhagen/atow-transcripts/tree/main/rules). Record the heading and printed page if known. A transcript is evidence, not proof that the printed page was checked.
3. For a correction, write a failing regression first. Check both sides of date cutoffs and distinguish campaign, birth and stage years. Exercise actual picker choices and current-format save/restore where relevant. A valid ID alone does not prove a player can select it.

## Check the result

Run from the generator root after installing dependencies:

- `npm run rules:inventory` checks references, shared overlay usage and audit counts. Uncited books are advisory.
- `npm run rules:verify` checks schema freshness, TypeScript, tests and the production build. It does not regenerate schemas. For intentional schema changes, run `npm run rules:schema` and review the diff first.

Update affected findings and the handoff. If the source text itself needs correction, follow [Rules transcription](https://github.com/BobRollenhagen/atow-transcripts/wiki/Rules-transcription-skill).

[Skill instructions](https://github.com/aerollen/atow-chargen/blob/master/.agents/skills/rules-audit/SKILL.md) · [Rules authoring](Rules-authoring)
