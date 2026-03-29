# plugin-authoring-compiler

Cross-platform plugin authoring, import, normalization, review, and release preparation for Codex and Claude.

`plugin-authoring-compiler` helps you start a new plugin, import an existing Claude-first or Codex-first plugin, normalize it into a canonical spec, review it for cross-platform compatibility, and emit release-ready manifests and marketplace metadata for both ecosystems.

## Status

This repository is currently in the design and implementation-planning stage.

The current focus is:

- freezing the product scope
- defining the canonical spec
- designing the bundled rule registry
- defining the coverage-audit gate
- planning the emitter and review pipeline

## Why This Exists

Cross-platform plugin authoring is repetitive and easy to get wrong.

Typical problems:

- a plugin starts as Claude-only or Codex-only
- names and terminology drift between ecosystems
- marketplace metadata gets added late and inconsistently
- manifest rules change over time
- release readiness depends on multiple schema and policy checks

This project treats those problems as a compiler problem:

- one canonical spec in
- platform-specific artifacts out
- deterministic bundled rules
- explicit review gates before release

## Product Definition

`plugin-authoring-compiler` is a cross-platform plugin authoring and release-preparation system.

Its canonical source of truth is `plugin.spec.yaml`. Platform-specific manifests and marketplace files may be migration inputs, but they are not long-term sources of truth.

It is responsible for:

- creating a new plugin skeleton from a neutral canonical shape
- importing an existing plugin from Claude-first or Codex-first layouts
- normalizing platform-specific inputs into a canonical plugin spec
- emitting Codex and Claude manifests
- emitting marketplace metadata for both ecosystems
- reviewing compatibility, naming, schema, and release readiness

It is not responsible for:

- generating arbitrary domain-specific plugin behavior
- acting as a generic plugin runtime
- submitting directly to official marketplaces
- fetching live platform rules during normal end-user execution

## Core Principles

### 1. Canonical Spec First

The source of truth is a single plugin spec, not platform manifests.

Platform-specific files may be migration inputs, but they should end up as generated outputs managed from the canonical spec.

In v1, declared public skills are platform-neutral in the canonical spec and apply to every enabled platform target.

### 2. Self-Contained at Runtime

Shipped plugin releases should work from bundled registry data and internal scripts.

The project may use upstream helper skills during development, but end users should not need them installed for runtime behavior.

### 3. Small Public Skill Surface

The product should expose a few orchestration skills and keep heavy logic in scripts and registry data.

Recommended public skills:

- `plugin-author`
- `plugin-import`
- `plugin-review`
- `plugin-release`

### 4. Gated, Deterministic Pipeline

The system should be built and validated in phases:

1. freeze the contract
2. build the rule registry
3. validate registry coverage
4. implement emitters
5. implement review gates
6. add public skills

## Planned Architecture

```text
plugin-authoring-compiler/
  README.md
  README.ko.md
  docs/
    plans/
  data/
    registry/
      codex/
      claude/
      cross-platform/
  scripts/
    sync_codex_rules.py
    sync_claude_rules.py
    normalize_rules.py
    coverage_audit.py
    emit_codex.py
    emit_claude.py
    emit_marketplace.py
    review_plugin.py
  skills/
    plugin-author/
    plugin-import/
    plugin-review/
    plugin-release/
```

## Canonical Workflow

### End User Workflow

1. Start a plugin from a neutral canonical shape, or import an existing plugin.
2. Normalize it into `plugin.spec.yaml`.
3. Generate Codex and Claude artifacts.
4. Generate marketplace metadata.
5. Run review checks.
6. Ship once the plugin is release-ready.

### Maintainer Workflow

1. Sync official docs, schemas, and representative examples.
2. Normalize them into bundled registry data.
3. Audit coverage for emitters and reviewers.
4. Version and ship updated registry snapshots with the plugin.

## Runtime and Dependency Strategy

This project is intentionally self-contained at runtime.

That means:

- use upstream skills like `skill-creator`, `plugin-creator`, and `writing-skills` as development guidance
- do not require those skills as shipped runtime dependencies
- vendor only the scripts, templates, and rule artifacts needed for deterministic behavior

## Naming Rationale

The repository is named `plugin-authoring-compiler` because the product is broader than migration alone and narrower than a general plugin creator.

It covers:

- authoring bootstrap
- import and migration
- normalization
- metadata emission
- release preparation

## Non-Goals

- building a plugin's business logic for the user
- replacing platform-native plugin documentation
- hiding platform differences completely
- supporting every arbitrary legacy repository shape in v1
- turning maintainer internals into many public-facing skills

## Repository Documents

- Design: [`docs/plans/2026-03-29-plugin-authoring-compiler-design.md`](./docs/plans/2026-03-29-plugin-authoring-compiler-design.md)
- Implementation plan: [`docs/plans/2026-03-29-plugin-authoring-compiler-implementation.md`](./docs/plans/2026-03-29-plugin-authoring-compiler-implementation.md)

## Near-Term Roadmap

- define the canonical plugin spec
- build the initial Codex and Claude rule registry
- validate registry coverage before generation begins
- add deterministic emitters for manifests and marketplace metadata
- add review gates for naming, schema drift, and release readiness
- add thin public skills on top of the internal pipeline
