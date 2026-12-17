Use **run-app** for a browser smoke test of the character generator. It serves a snapshot of the working tree in Docker and drives headless Chromium. For ordinary local development without Docker, see [Development](Development).

> Use run-app to check that a new character can reach Stage 3. Inspect the screenshots and report console errors.

## Run the smoke test

The supplied shell scripts target Docker with Colima on macOS. From the repository root, run these in separate terminals:

1. Start `bash .claude/skills/run-app/serve.sh`. Wait for the server at http://localhost:4200. Restart it after source edits; the container does not follow changes.
2. Run `bash .claude/skills/run-app/drive.sh`. Add `check` to type-check the driver first.
3. Inspect the console output and screenshots in `~/.cache/atow-drive`. Confirm the form opened and the expected stages appeared. A screenshot of only New/Load is not a pass.
4. Stop the server with `docker rm -f atow-serve`.

The driver picks available options by position. It checks the workflow, not the correctness of a particular XP award. Use [Rules audit](Rules-audit-skill) for those checks.

[Skill instructions](https://github.com/aerollen/atow-chargen/blob/master/.claude/skills/run-app/SKILL.md)
