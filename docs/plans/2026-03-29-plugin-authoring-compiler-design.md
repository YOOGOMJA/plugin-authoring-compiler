# Plugin Authoring Compiler Design

**Date:** 2026-03-29

## Goal

Build a cross-platform plugin authoring and release-preparation system for Codex and Claude.

The product should help users:

- start a new plugin from a neutral canonical shape
- import an existing Claude-first or Codex-first plugin
- normalize it into a canonical spec
- emit release-ready manifests and marketplace metadata
- review compatibility and publish readiness

## Product Definition

This product is a `cross-platform plugin authoring and release-preparation system`.

It is not just a metadata generator. It includes plugin bootstrap and migration support because users may begin with Claude-specific or Codex-specific structures and terminology.

It is also not a general plugin behavior generator. It does not own the domain logic of the plugin being authored.

## Scope

### In Scope

- Create a new plugin skeleton from a neutral canonical spec
- Import an existing Claude-first or Codex-first plugin
- Normalize existing platform-specific metadata into a canonical spec
- Generate Codex and Claude manifests from the canonical spec
- Generate marketplace metadata for both ecosystems
- Review naming, schema drift, compatibility, and release readiness
- Support versioned bundled rule/cache data inside the shipped plugin

### Out of Scope

- Generating the actual domain-specific skill content for arbitrary plugins
- Automatic submission to official marketplaces
- Runtime live-fetch of platform rules and docs
- Hard runtime dependency on upstream helper skills
- Full migration support for every arbitrary repository layout

## Core Model

### Source of Truth

Use a single canonical spec file as the authority for authored plugins.

Recommended file:

- `plugin.spec.yaml`

### Outputs

Treat platform-specific files as possible migration inputs, but not as long-term sources of truth.

Examples:

- `.codex-plugin/plugin.json`
- `.claude-plugin/plugin.json`
- Codex marketplace metadata
- Claude marketplace metadata
- review and release readiness reports

## Architecture

### Public Skills

Keep the public skill surface small.

- `plugin-author`
- `plugin-import`
- `plugin-review`
- `plugin-release`

For v1, canonical public skills are declared once in `plugin.spec.yaml` and are emitted to every enabled platform target. Platform-specific public-skill divergence is deferred to a future contract version.

These skills orchestrate internal scripts and bundled registry data.

### Internal Scripts

- `sync_codex_rules.py`
- `sync_claude_rules.py`
- `normalize_rules.py`
- `coverage_audit.py`
- `emit_codex.py`
- `emit_claude.py`
- `emit_marketplace.py`
- `review_plugin.py`

### Bundled Data

Use a bundled registry/cache for deterministic behavior in shipped releases.

Recommended layout:

```text
data/
  registry/
    codex/
      rules.json
      examples.json
      sources.lock.json
    claude/
      rules.json
      examples.json
      sources.lock.json
    cross-platform/
      compatibility.json
      naming.json
      release-policy.json
```

## Dependency Strategy

The shipped plugin must be self-contained at runtime.

Use `skill-creator`, `plugin-creator`, and `writing-skills` as maintainer guidance during development, not as runtime dependencies for end users.

Vendor only the scripts, templates, and rule artifacts that are required for deterministic behavior. Do not copy whole upstream skill documents unless intentionally forking them.

## Perspective Review

### From `skill-creator`

- Keep the public skill surface small and explicit.
- Put deterministic behavior in `scripts/`, rule material in bundled data, and only essential orchestration in `SKILL.md`.
- Prefer reusable resources over long instructional duplication.

### From `plugin-creator`

- Keep plugin creation in scope, but define it narrowly as bootstrap, import, and normalization.
- Treat generated manifests and marketplace files as outputs of a compiler-like pipeline.
- Do not turn the product into a general plugin framework or domain logic generator.

### From `writing-skills`

- Build the system with hard gates between phases.
- Do not let cache, emitters, reviewers, and public skills evolve as one undifferentiated feature.
- Require deterministic artifacts, failure fixtures, and explicit validation before advancing to the next phase.

## Failure Modes

- Scope creep into a general plugin IDE or plugin content generator
- Too many public skills causing routing ambiguity
- Registry/cache drift from official rules
- Platform-specific manifests becoming informal sources of truth instead of generated outputs
- Mixed evolution of cache, emitters, reviewers, and skills without hard gates

## Recommended Product Name

`plugin-authoring-compiler`

Reasoning:

- broader than migration alone
- narrower and clearer than generic plugin creator
- matches the canonical-spec-to-platform-artifacts model
