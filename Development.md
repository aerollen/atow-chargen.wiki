# Development

This guide covers local setup, tests, builds, and the repository's deployment tooling. For editing game content, see [Rules authoring](https://github.com/aerollen/atow-chargen/wiki/Rules-authoring).

## Prerequisites and setup

Use Git, Node.js, and npm. CI uses Node 22 and npm 11.21.3. Choose a Node patch supported by the installed Angular toolchain; the inspected Angular CLI declares `^22.22.3 || ^24.15.0 || >=26.0.0`. The schema script's older minimum of Node 22.7 is not sufficient guidance for the whole application.

Clone the repository and install from its lockfile:

```sh
git clone https://github.com/aerollen/atow-chargen.git
cd atow-chargen
npm ci
```

To reproduce CI's npm version for installation:

```sh
npm exec --yes --package=npm@11.21.3 -- npm ci
```

Use the project-local Angular CLI through npm scripts; a global Angular CLI installation is not required. Dependency versions and scripts are defined in [package.json](https://github.com/aerollen/atow-chargen/blob/master/package.json).

## Common commands

Run these from the repository root:

| Command | Purpose |
| --- | --- |
| `npm start` | Start the development server bound to 127.0.0.1. |
| `npm run build` | Build using the development configuration. |
| `npm run watch` | Rebuild the development output when sources change; this is not a dev server. |
| `npm test` | Run Angular's test target with coverage. |
| `npm test -- --watch=false` | Run tests with coverage once. |
| `npm run ng -- test --watch=false` | Run the one-shot unit-test command used by CI, without requesting coverage. |
| `npm run rules:schema` | Regenerate committed rule schemas. |

The normal dev-server address is [127.0.0.1:4200](http://127.0.0.1:4200/); use the address printed by the CLI if the port differs. Source changes rebuild/reload the application.

## Project map

| Location | Responsibility |
| --- | --- |
| [src/app/chargen](https://github.com/aerollen/atow-chargen/tree/master/src/app/chargen) | Life-path UI, character summary, vitals, and wrap-up. |
| [src/app/rules-engine](https://github.com/aerollen/atow-chargen/tree/master/src/app/rules-engine) | Catalog, timelines, tags, evaluation, XP, parsing, and validation. |
| [src/rules](https://github.com/aerollen/atow-chargen/tree/master/src/rules) | Bundled rule JSON and generated schemas. |
| [src/app/character](https://github.com/aerollen/atow-chargen/tree/master/src/app/character) | Character model and versioned saved-choice schema. |
| [src/app/utils](https://github.com/aerollen/atow-chargen/tree/master/src/app/utils) | XP-selection widgets, formatting pipes, and shared presentation helpers. |
| [tools](https://github.com/aerollen/atow-chargen/tree/master/tools) | Rule-schema generation. |
| [angular.json](https://github.com/aerollen/atow-chargen/blob/master/angular.json) | Build, serve, unit-test, and deploy targets. |

Reuse shared engine functions instead of duplicating rules in components. See [Components](https://github.com/aerollen/atow-chargen/wiki/Components) for the UI responsibilities.

## Tests and validation

The unit-test target uses Angular's unit-test builder with **Vitest**, not Karma. Tests live beside implementation files as .spec.ts files. The configured testing build enables Zone.js testing support; [test-setup.ts](https://github.com/aerollen/atow-chargen/blob/master/src/test-setup.ts) initializes Angular's test environment.

For behavioral changes, start with a focused regression test, implement the change, then run the relevant checks. Test observable behavior and rule outcomes rather than mirroring implementation details. Reuse existing test fixtures/helpers.

For rule changes:

1. Add meaningful boundary/prerequisite/XP coverage.
2. Edit the data and regenerate schemas where definitions change.
3. Run the relevant tests, including schema freshness, bundled validation, and consistency checks.
4. Exercise affected UI and saved-character replay where appropriate.

Schema generation is not semantic validation. See [Rules authoring](https://github.com/aerollen/atow-chargen/wiki/Rules-authoring) for the validation layers.

No end-to-end target is configured in angular.json. The README's generic ng e2e text is not evidence of an installed E2E test suite.

## Builds

Build output is written under dist/atow-chargen/browser. This is generated output, not the source to edit.

The npm build script explicitly selects **development**, even though the build target's default configuration is production. For a production build with the repository's GitHub Pages base path:

```sh
npm run ng -- build --configuration production --base-href /atow-chargen/
```

Production builds apply the budgets and output hashing configured in angular.json. Check the build configuration and base path when investigating differences between local and hosted behavior.

## CI and pull-request previews

| Workflow | Behavior |
| --- | --- |
| [Tests](https://github.com/aerollen/atow-chargen/blob/master/.github/workflows/test.yml) | Runs on master pushes and PRs targeting master; installs dependencies and runs one-shot unit tests. |
| [Build PR preview](https://github.com/aerollen/atow-chargen/blob/master/.github/workflows/pr-preview-build.yml) | Builds production output for eligible PR events, using a PR-specific base path, and uploads a short-lived preview artifact. |
| [Publish PR preview](https://github.com/aerollen/atow-chargen/blob/master/.github/workflows/pr-preview-publish.yml) | Uses the pr-previews environment and publisher script to update previews/PRs; also handles closed PR events. |

Preview publishing depends on its configured environment/token and is distinct from updating the main hosted application. A successful preview or merged source change does not by itself prove the main site was deployed.

## Deployment tooling

The repository exposes these existing commands; they are **not** part of a normal local test run:

| Command | Existing behavior |
| --- | --- |
| `npm run cleanup` | Runs cleanup.ps1, deleting contents beneath dist and docs. |
| `npm run copy` | Copies browser build output into docs and creates docs/404.html from index.html. |
| `npm run ghpage` | Runs the Angular GitHub Pages deploy target with /atow-chargen/ as the base path. |
| `npm run publish` | Runs cleanup, build, copy, and ghpage sequentially using `run-s cleanup build copy ghpage`; stops if a step fails. |

The cleanup/copy wrappers invoke Windows PowerShell and assume repository-relative paths. Publishing changes hosted content; use it only when intending to deploy.

Sequential execution prevents cleanup from deleting output while the build is running. The copy step still copies the development build, while ghpage invokes a separate deploy builder; do not assume both outputs use identical settings.

The publish steps run sequentially. Older checkouts may still contain the parallel cleanup/build command; inspect package.json before publishing.

See [cleanup.ps1](https://github.com/aerollen/atow-chargen/blob/master/cleanup.ps1), [copy.ps1](https://github.com/aerollen/atow-chargen/blob/master/copy.ps1), and package.json before changing deployment behavior.

## Editor support and contributions

[VS Code tasks](https://github.com/aerollen/atow-chargen/blob/master/.vscode/tasks.json) expose start/test commands. The start task recognizes current Angular bundle completion/failure and local-server messages; the test task uses --watch=false and exits after one run. The obsolete Karma port-9876 browser launch has been removed in the accompanying editor configuration update.

[Editor settings](https://github.com/aerollen/atow-chargen/blob/master/.vscode/settings.json) associate rule JSON with schemas, including life-events.json and life-events.schema.json in the accompanying editor configuration update.

Keep changes scoped and explain the problem, approach, and checks performed. The [README](https://github.com/aerollen/atow-chargen/blob/master/README.md) permits AI-assisted contributions but asks for understandable changes and clear PR descriptions.

Deferred functionality belongs in [BACKLOG.md](https://github.com/aerollen/atow-chargen/blob/master/BACKLOG.md), not in claims of completed support. Use [Save and Load](https://github.com/aerollen/atow-chargen/wiki/Save-and-Load) when reviewing saved-choice compatibility.
