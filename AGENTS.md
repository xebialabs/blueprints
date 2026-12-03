# Blueprints Agent Guide

Blueprint definitions (templates + `blueprint.yaml`) consumed by `xl-cli` (`xl blueprint`). Published as a zip to Nexus and synced to `https://dist.xebialabs.com/public/blueprints/`.

## Layout

- `aws/`, `azure/`, `gcp/`, `kubernetes/`, `docker/`, `devsecops/`, `xl-devops-platform/` – blueprint groups; each blueprint is a folder with `blueprint.yaml`, templates, and optional `__test__/`.
- `fragments/` – reusable blueprint fragments; `blueprint-skeleton/` – template for new blueprints; `showcases/` – examples.
- `generate_index.py` – builds `index.json` from the directory structure.
- `xl-yaml-test` – prebuilt Linux binary that runs blueprint tests; `xlw` – xl wrapper script.
- `integration_tests.sh` – runs all blueprint tests (or selected ones).
- `build.gradle.kts`, `buildSrc/`, `gradle.properties` – Gradle (Kotlin DSL) packaging/release; `Jenkinsfile` – push to dist server.
- `documentation/` – Docusaurus source (yarn); `docs/` – built static site output. `.github/` – PR/issue templates, manual CI workflow.

## Build / test

- Test all blueprints: `./integration_tests.sh`
- Test selected: `./integration_tests.sh -b aws/datalake -b kubernetes/foo`
- Tests live in `<blueprint>/__test__/test*.yaml` with an answers file (see README).
- Generate index: `python3 generate_index.py`
- Package: `./gradlew buildBlueprints` (zip of blueprints + index.json in `build/`). Gradle needs Nexus credentials (`nexusBaseUrl`, `nexusUserName`, `nexusPassword` properties) and internal plugins.
- Docs site: `cd documentation && yarn && yarn start|build`.
- No lint step.

## Conventions

- New blueprint: new folder with `blueprint.yaml`; follow `CONTRIBUTING.md` and `blueprint-skeleton/`; add `__test__` tests.
- Changes needing a new xl-cli version must be compatible with the branch's xl-cli release.
- Never commit real credentials; `integration_tests.sh` writes dummy AWS credentials to `~/.aws` if missing.

## Branches

`master` = next (27.1.x); `26.3.x-maintenance`; `26.1.x-maintenance`. All three exist. Older `*.x-maintenance` and many version-tagged branches also exist on the remote.

## Gotchas

- `blueprintsCopy` only packages the listed top-level dirs (aws, azure, blueprint-skeleton, devsecops, docker, gcp, kubernetes, xl-devops-platform); a new top-level dir must be added in `build.gradle.kts` (note `fragments/` is not in that list).
- `CONTRIBUTING.md` still mentions `integration_tests.py` and a `development` branch; the actual script is `integration_tests.sh`.
- The Jenkinsfile only rsyncs to the dist server; it does not run tests.
