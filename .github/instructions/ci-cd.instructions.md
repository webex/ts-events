---
applyTo: ".github/workflows/**,release.config.js,package.json,rollup.config.js"
name: ts-events CI/CD
description: Use when reviewing pull-request checks, builds, package entry points, or semantic-release behavior.
---

# CI/CD Instructions

## Pull-request checks

- Read `.github/workflows/pull-request-checks.yml` before changing or describing CI.
- Pull requests install with Yarn, then run `yarn test:lint` and `yarn test:coverage`.
- Prettier, spelling, build, TypeScript validation, browser integration scripts, and the aggregate `yarn test` command are not current pull-request gates.
- Do not describe scripts without working configuration as CI coverage.

## Build and package outputs

- Rollup builds ESM, CommonJS, UMD, minified UMD, and TypeScript declaration outputs from `src/index.ts`.
- Keep `package.json` entry points aligned with Rollup outputs.
- The browser build resolves `events` through the configured Node polyfill.
- Generated API files belong under `docs/api/`, with temporary extractor output under `docs/temp/`.
- Cleanup must not delete maintained files under `docs/contributing/` or `docs/knowledge-base/`.

## Release

- semantic-release runs on pushes to `main`.
- The next version is derived from Conventional Commit types on merged commits.
- The workflow publishes to the public npm registry through npm Trusted Publishing (GitHub OIDC).
  The npm trusted publisher is bound to the `webex/ts-events` repository, the `release.yaml` workflow file, and the `npm-publish` environment.
- The `validate-and-build` job runs lint, tests, and build on a GitHub-hosted runner with read-only permissions and no publish credentials, then uploads `dist/` as an artifact.
- The `release` job runs on a GitHub-hosted runner because npm does not support Trusted Publishing on self-hosted runners.
  It requests `id-token: write`, installs dependencies with `--ignore-scripts`, downloads the `dist/` artifact without rebuilding, and runs `yarn release`.
- semantic-release pushes the release commit and version tag before it publishes to npm.
  If the tag exists but npm does not have that version, rerunning can skip the upload. Treat this as a release incident.
- The release commit includes the updated changelog and package manifest, plus any lockfile changes.
- Treat changes to `src/index.ts`, exported signatures, entry points, bundles, or runtime dependencies as compatibility-sensitive.

## Failure triage

- **Build or test failure in a PR** — fix the issue before rerunning.
- **Infrastructure failure** (runner, registry, or network) — rerun after it recovers.
- **Release failure on `main`** — check the Git tag and the exact npm version before retrying.

## Safety

- Never expose or log CI secrets.
- Do not add a stored npm publish token to the workflow.
- Do not run semantic-release or npm publishing locally unless the user explicitly requests a coordinated release.
