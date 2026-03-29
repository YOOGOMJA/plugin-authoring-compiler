# Project Memory

- This project builds `plugin-authoring-compiler`, a cross-platform plugin authoring and release-preparation system for Codex and Claude.
- Keep `create/import/normalize/review/release-prep` in scope.
- Keep arbitrary plugin domain behavior generation out of scope.

# Source Of Truth

- Use `plugin.spec.yaml` as the canonical source of truth once it exists.
- Treat platform-specific manifests and marketplace files as possible migration inputs, but not long-term sources of truth.
- Do not edit generated outputs as if they were primary design inputs.

# Architecture Rules

- Keep the public skill surface small: prefer a few orchestration skills over many narrow public skills.
- Keep heavy logic in internal scripts and bundled registry data.
- Keep the shipped plugin self-contained at runtime.
- Use upstream helper skills as maintainer guidance, not as runtime dependencies.

# Execution Order

- Freeze the contract before building emitters.
- Build the rule registry before adding public skills.
- Validate registry coverage before generation starts.
- Add review gates before calling the pipeline release-ready.

# Documentation Rules

- Keep instructions specific and easy to scan.
- Use bullets and headings instead of dense prose.
- Update memories and docs when the approved design changes.
- Keep `README.md` and `README.ko.md` aligned in scope and roadmap.
- Use `README.md` for the product overview and the design doc in `docs/plans/` for the approved scope.

# Current Commands

- No stable build, test, or lint commands exist yet in this repository.
- When executable scripts are added, document the common commands here.
