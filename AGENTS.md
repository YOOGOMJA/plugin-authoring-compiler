# AGENTS.md

## Project Scope

- This repository defines `plugin-authoring-compiler`, a cross-platform plugin authoring and release-preparation system for Codex and Claude.
- Keep `create/import/normalize/review/release-prep` in scope.
- Keep arbitrary plugin domain behavior generation out of scope.

## Source Of Truth

- Treat `plugin.spec.yaml` as the canonical source of truth once it exists.
- Treat platform-specific manifests and marketplace files as possible migration inputs, but not long-term sources of truth.
- Do not let generated files become informal sources of truth.

## Current Repository State

- The repository is still in design and planning.
- The approved scope and architecture live in:
  - `docs/plans/2026-03-29-plugin-authoring-compiler-design.md`
  - `docs/plans/2026-03-29-plugin-authoring-compiler-implementation.md`

## Working Rules

- Keep the public skill surface small.
- Prefer internal scripts and bundled registry data over many public skills.
- The shipped plugin must be self-contained at runtime.
- Use upstream helper skills as development guidance, not runtime dependencies.
- Vendor only the scripts, templates, and rule artifacts needed for deterministic behavior.

## Build Order

Implement in this order:

1. freeze the contract
2. build the rule registry
3. validate registry coverage
4. implement emitters
5. implement review gates
6. add public skills

Do not skip the registry coverage gate.

## Documentation Rules

- Keep `README.md` as the primary product overview.
- Keep `README.ko.md` aligned in scope and meaning.
- When the approved design changes, update the design doc first, then update the README files.
- Keep docs concise and explicit about what is in scope and out of scope.

## If You Add Code

- Add or update fixtures before broadening the pipeline.
- Prefer deterministic scripts over prompt-only logic for normalization, emission, and review.
- Add failure fixtures for reviewer and coverage-audit behavior.
- Do not introduce runtime live-fetch as the default path.
