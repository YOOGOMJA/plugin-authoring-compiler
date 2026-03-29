# Plugin Authoring Compiler Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build the first maintainable version of a cross-platform plugin authoring and release-preparation system.

**Architecture:** Use a canonical plugin spec as the source of truth, a bundled registry/cache as the rule source, deterministic emitters for platform outputs, and a small public skill surface for orchestration. Implement the system as a gated pipeline so each layer is validated before the next depends on it.

**Tech Stack:** Markdown docs, YAML/JSON specs, Python scripts, skill folders, bundled registry data

---

### Task 1: Freeze the Contract

**Files:**
- Create: `plugin.spec.yaml` example fixture
- Create: `docs/spec/plugin-spec.md`
- Create: `tests/fixtures/minimal-plugin-spec.yaml`

**Step 1: Define canonical spec fields**

Document the minimal fields needed for:

- identity
- versioning
- authorship
- skill inventory
- platform targets
- marketplace targets
- release settings

**Step 2: Define expected outputs**

List the exact outputs for:

- Codex manifest
- Claude manifest
- Codex marketplace entry
- Claude marketplace entry
- release review report

**Step 3: Add at least one minimal fixture**

Create a tiny canonical spec fixture that represents a neutral plugin.

**Step 4: Validate ambiguity is removed**

Check that the fixture maps to one clear output shape per target.

### Task 2: Build the Registry Pipeline

**Files:**
- Create: `scripts/sync_codex_rules.py`
- Create: `scripts/sync_claude_rules.py`
- Create: `scripts/normalize_rules.py`
- Create: `data/registry/.gitkeep` or initial registry files

**Step 1: Define raw source snapshot format**

Capture:

- source URL
- fetch date
- source kind
- version or hash when available

**Step 2: Define normalized registry format**

Normalize platform rules into deterministic JSON structures.

**Step 3: Add lock metadata**

Record provenance in `sources.lock.json`.

**Step 4: Validate deterministic normalization**

Run normalization twice against the same raw inputs and verify stable outputs.

### Task 3: Add Coverage Audit

**Files:**
- Create: `scripts/coverage_audit.py`
- Create: `docs/spec/registry-coverage.md`
- Create: `tests/fixtures/broken-registry/`

**Step 1: Define required registry fields**

List all fields emitters and reviewers depend on.

**Step 2: Implement coverage audit**

Fail when required normalized data is missing.

**Step 3: Add failing fixture**

Create a broken registry fixture missing required fields.

**Step 4: Validate expected failure**

Run the audit and confirm it fails for the broken fixture.

### Task 4: Implement Emitters

**Files:**
- Create: `scripts/emit_codex.py`
- Create: `scripts/emit_claude.py`
- Create: `scripts/emit_marketplace.py`
- Create: `tests/fixtures/expected-output/`

**Step 1: Emit Codex manifest**

Generate `.codex-plugin/plugin.json` from canonical spec and registry rules.

**Step 2: Emit Claude manifest**

Generate `.claude-plugin/plugin.json` from canonical spec and registry rules.

**Step 3: Emit marketplace metadata**

Generate platform-appropriate marketplace entries.

**Step 4: Add golden fixtures**

Compare generated output against checked-in expected files.

### Task 5: Implement Review Gates

**Files:**
- Create: `scripts/review_plugin.py`
- Create: `tests/fixtures/review/`
- Create: `docs/spec/review-rules.md`

**Step 1: Define review checks**

Include:

- naming drift
- schema drift
- compatibility gaps
- marketplace violations
- release readiness

**Step 2: Add intentionally broken fixtures**

Each fixture should fail for one clear reason.

**Step 3: Validate failure specificity**

Ensure the review output identifies the right reason.

### Task 6: Add Public Skills

**Files:**
- Create: `skills/plugin-author/SKILL.md`
- Create: `skills/plugin-import/SKILL.md`
- Create: `skills/plugin-review/SKILL.md`
- Create: `skills/plugin-release/SKILL.md`

**Step 1: Keep skills thin**

Each skill should orchestrate the correct internal script and registry path.

**Step 2: Add `agents/openai.yaml` only where helpful**

Use invocation policy intentionally. Avoid overexposing internal helper flows.

**Step 3: Forward-test realistic prompts**

Use baseline and post-skill scenarios to verify routing and behavior.

### Task 7: Documentation and Release Prep

**Files:**
- Create: `README.md`
- Create: `README.ko.md`
- Create: `docs/maintainers/rule-sync.md`

**Step 1: Document product scope**

Explain create/import/normalize/emit/review boundaries.

**Step 2: Document maintainer workflow**

Explain registry sync and normalization flow.

**Step 3: Document user workflow**

Explain how end users author and prepare plugins.

## Advancement Rule

Do not advance to the next phase until the current phase has:

- deterministic artifacts
- at least one failing fixture or pressure scenario
- a passing validation path
- a documented failure mode
