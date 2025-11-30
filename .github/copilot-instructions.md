# Copilot / AI Agent Instructions — testing-space

> Summary

This repository currently contains only a single `README.md` with the text "just messing around." There are no source files, build, test, or CI configs present. The default branch is `main`.

If a codebase is added, follow these repository-specific instructions before making large changes.

---

## Quick checklist for AI agents

1. Inspect repository root for build files and language indicators (files like `package.json`, `pyproject.toml`, `requirements.txt`, `go.mod`, `Cargo.toml`, `pom.xml`, `Makefile`, `Dockerfile`).
2. If no code is present, DO NOT add substantial code or scaffolding without a clear instruction from the repository owner. Instead, open an issue suggesting the desired project type or ask for clarification.
3. Reference `README.md` for human-provided build instructions. Here the README is minimal and does not provide build guidance.
4. If asked to add code, propose a concrete plan and confirm with the user before implementing (file structure, language, build system, tests, CI).
5. Follow default branch `main` for pull requests and base your changes there unless directed otherwise.

---

## How to determine a "build" for this repo

This repository does not contain buildable artifacts.

- If you need to determine how to build the workspace, check for these files in order and use the corresponding command if found:
  - `package.json` → `npm ci && npm run build` (or `pnpm`/`yarn` equivalents)
  - `pyproject.toml` or `requirements.txt` → `python -m pip install -r requirements.txt` then `pytest` to run tests (or run whatever is in `scripts`/`tox`)
  - `Makefile` → `make build` or `make` as project defines
  - `Cargo.toml` → `cargo build` and `cargo test`
  - `go.mod` → `go build ./...` & `go test ./...`
  - `pom.xml` → `mvn -DskipTests=false test` or `mvn package`

- If none of those exist (as is the case now), consider this repository "empty"; do not invent a build system.

---

## Developer workflows and patterns (what to check)

Because this repository currently has no code, there are no enforced conventions or CI workflows to follow. When adding changes or advising the user, use language-specific best practices and confirm which pattern the owner prefers:

- File layout: place code under `src/` for many languages or use the conventional layout (`lib/`, `pkg/`, `cmd/` for Go; `src/`/`tests/` for Python/JavaScript).
- Tests: Use standard testing directories and frameworks for the language (e.g., `tests/` + `pytest`, `test/` + Jest, `go test` packages).
- Build & CI: If a GitHub Action is to be added, add a minimal `ci.yml` under `.github/workflows/` with the preferred OS/runtime and commands.

---

## When adding code (explicit steps for the agent)

1. Ask the user which language and framework they prefer and whether they want a scaffolded example.
2. Propose a minimal scaffold plan (one example / small app, build commands, tests, and a README update). Example proposal must include the following explicit items:
   - Directory layout (e.g., `src/`, `tests/`, `Dockerfile`, `README.md` updates)
   - Tooling choices (e.g., `npm` + `jest`, `poetry` + `pytest`, `cargo` + `rust` tests)
   - Commands to build, test, and run locally
   - CI file content if requested
3. After user confirmation, implement incremental changes in a separate branch and include a clear PR summary describing the design and a human-readable set of build/test steps.

---

## Safety & clarification rules

- If you cannot detect the language or target platform, ask the user to confirm before generating code.
- Keep the changes minimal and scoped to a single purpose (scaffold, sample service, README update) unless instructed otherwise.
- When creating a build or CI configuration, document the exact commands in `README.md`.

---

## Useful files to look for (if/when present)

- `README.md` — top-level description or build steps the owner may have added
- `package.json`, `yarn.lock`, `pnpm-lock.yaml` — Node projects
- `pyproject.toml`, `Pipfile`, `requirements.txt` — Python
- `Cargo.toml` — Rust
- `go.mod` — Go
- `pom.xml`, `build.gradle` — Java / Kotlin
- `Dockerfile`, `Makefile` — common build or runtime indicators
- `.github/workflows/*` — CI steps

---

## If you add a build/test/CI flow, add these to the PR

- Update `README.md` with a short "Build / Test" section showing commands to run locally and in CI.
- Add a minimal `ci.yml` under `.github/workflows/` that runs the build and test commands on `ubuntu-latest`.
- Add tests and at least one example to prove the build commands

---

If anything here is unclear or you want a different behavior (e.g., automatic scaffolding for a particular language), ask for clarification — do not assume it.


<!-- End of file -->