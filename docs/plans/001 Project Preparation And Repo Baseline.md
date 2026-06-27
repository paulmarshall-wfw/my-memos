# 001 Project Preparation And Repo Baseline

## Goal

Create the maintained repository baseline for the native iOS/iPadOS and Android apps without implementing product features yet.

## Scope

- Root documentation and repo hygiene.
- Root command surface for install, build, test, lint, and verify where practical.
- Monorepo directories for `apps/ios`, `apps/android`, `docs/specs`, `docs/build-logs`, and `scripts`.
- Versioning source of truth and Build Mode policy.
- Initial diagnostics and troubleshooting expectations.

## Implementation Steps

1. Inspect the current repo state.
   - Run `git rev-parse --show-toplevel`.
   - Run `git branch --show-current`.
   - Run `git rev-parse --short HEAD`; if it fails because the repo has no commits, record that explicitly.
   - Run `git status --short` and preserve unrelated untracked files such as `.DS_Store`.

2. Add root project files.
   - Create `README.md` with project purpose, target platforms, local-first behavior, non-goals, setup outline, and verification commands.
   - Create root `AGENTS.md` from the canonical project baseline, then fill only verified facts for this repo.
   - Add `.gitignore` for Xcode, SwiftPM, Gradle, Android Studio, local env files, build outputs, simulator artifacts, and OS files.
   - Add `.editorconfig`.
   - Add `VERSION` with `0.1.0` as the initial development version.
   - Add `.env.example` only if a future root script needs non-secret environment configuration. Do not create secret placeholders that the apps do not use.

3. Create directory structure.
   - `apps/ios/`
   - `apps/android/`
   - `docs/specs/`
   - `docs/build-logs/`
   - `scripts/`
   - Keep empty directories visible with a short `README.md` or `.gitkeep` where needed.

4. Define root command policy.
   - Add a `Makefile` or `scripts/verify.*` only if it improves repeatability across Xcode and Gradle.
   - Document commands before they are implemented as `not available until slice N`, not as working commands.
   - Planned command shape:
     - `make test-ios`
     - `make test-android`
     - `make build-ios`
     - `make build-android`
     - `make verify`

5. Establish documentation baseline.
   - Keep the PRD in `docs/`.
   - Keep this build plan in `docs/plans/`.
   - Add `docs/specs/README.md` describing the contract documents that later slices will create.
   - Add `docs/testing.md` with the intended test layers and device coverage.

6. Add initial build-log policy.
   - Create `docs/build-logs/README.md` explaining that future technical slices write monthly entries.
   - Do not add a monthly build-log entry for this planning-only work unless this slice also creates executable setup, build, or verification behavior.

## Verification

- Run `git status --short` and confirm all new files are intentional.
- Run `git diff --check`.
- If a root `Makefile` or verification script is added, run its help or no-op target.
- Confirm `README.md`, `AGENTS.md`, and `docs/testing.md` do not claim commands that do not exist.
- Confirm no `latest` labels, release tags, publishing steps, or store distribution steps were introduced.

## Done Criteria

- A fresh session can understand the repo purpose, structure, version policy, and future verification flow from root docs.
- The repo has a clear place for each app and shared specs.
- Build Mode is explicit.
