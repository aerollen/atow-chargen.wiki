# Troubleshooting

Common questions about the current generator. For setup and command details, see [Development](https://github.com/aerollen/atow-chargen/wiki/Development).

## Character creation

| Question | What to check |
| --- | --- |
| Why is an affiliation or module missing? | Birth/stage year, incoming affiliation, earlier tags, prerequisites, available time, and implemented content. Not all published content is bundled. |
| Why can I select a module before meeting its stat minimum? | Some stat prerequisites are deferred until finishing. Review the remaining requirements; selection is not proof that the final character meets them. |
| Why is the next stage hidden? | Finish the current selections, required parameters, XP allocations, and accepted life event. |
| Why is Wrapup missing? | Complete the selected stages, resolve birth-context problems, avoid overrunning the starting year, and check whether another eligible education/real-life choice still fits. |
| Why did later choices disappear after an edit? | Earlier choices determine later availability and dates. Changes can reset dependent stages and invalidate wrap-up adjustments. |
| Why does a negative life event ask me to allocate XP? | Negative outcomes assign losses. Complete the signed budget using valid options. |
| Does choosing an archetype change every option/event? | No comprehensive archetype-driven behavior should be assumed merely because an archetype can be selected and saved. |

See [Home](https://github.com/aerollen/atow-chargen/wiki), [Requirement](https://github.com/aerollen/atow-chargen/wiki/Requirement), and [Wrap-up](https://github.com/aerollen/atow-chargen/wiki/Wrap-up).

## XP and wrap-up

- **Totals differ from raw awards:** resolved totals account for opposed traits, applicable bounds/refunds, and other ledger interactions. Do not add refunds twice.
- **A minus button is disabled or behaves differently across rows:** it may undo a purchase, optimize excess XP, or allow a supported attribute reduction. Read the button title; it is not a general delete action.
- **A new trait or specialty cannot be purchased as expected:** these systems are incomplete. See [BACKLOG.md](https://github.com/aerollen/atow-chargen/blob/master/BACKLOG.md).
- **An unmet requirement remains after opening wrap-up:** opening the tab is not a completion certificate. Review requirements and supported adjustments with the GM.

## Saving and loading

| Problem | Next step |
| --- | --- |
| Where is my save? | Check the browser's downloads. Save creates a JSON download, not a cloud account entry. |
| Loading reports invalid JSON or an unsupported version | Use an original generator file; unrelated formats are not automatically converted. |
| Only part of a character loaded | Keep the original file, inspect warnings, and repair the earliest unavailable/incomplete choice. Later stages may depend on it. |
| A save changed after a rules update | Files replay choices against current rules rather than embedding the old ruleset. Review requirements, XP, and warnings. |

See [Save and Load](https://github.com/aerollen/atow-chargen/wiki/Save-and-Load).

## Development

- **Dependency installation fails:** check the Node/npm versions in Development and use the lockfile. CI's installation command pins npm 11.21.3.
- **Rule JSON is rejected:** inspect schema/parser errors, regenerate schemas after relevant definition changes, then run validation tests. Generation alone is not semantic validation.
- **A task appears stuck:** read terminal output. Start is intentionally long-running; the configured test task exits after one run.
- **A browser debugger tries port 9876:** that is an obsolete Karma configuration, not the current Vitest setup. Use the repository's current configuration.
- **Local and hosted behavior differ:** check source/deployment versions, build configuration, and base path. A PR preview is separate from the main site.

## Reporting a problem

Open a [project issue](https://github.com/aerollen/atow-chargen/issues) with reproduction steps, relevant dates/choices, expected and observed behavior, and any load/build errors. Include the source revision or hosted URL where possible.

For a rules discrepancy, give the printed source page, printing, and applicable errata. Share a saved character only after reviewing its name and free-text fields. See [Helpful Resources](https://github.com/aerollen/atow-chargen/wiki/Helpful-Resources) for citation guidance.
