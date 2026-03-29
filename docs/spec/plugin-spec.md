# Plugin Spec Contract

## Purpose

`plugin.spec.yaml` is the canonical source of truth for authored plugins in this repository.

Platform-specific manifests and marketplace files may be imported as migration inputs, but they are not long-term sources of truth.

## Minimal Canonical Shape

The minimal v1 contract is a YAML document with these required top-level sections:

- `spec_version`
- `plugin`
- `authors`
- `skills`
- `targets`
- `release`

### `spec_version`

Required fields:

- `spec_version`: integer contract version for the canonical plugin spec

Notes:

- Task 1 freezes contract version `1` for every checked-in fixture in this repository.

### `plugin`

Required fields:

- `plugin.id`: stable canonical slug for the plugin
- `plugin.name`: human-readable display name
- `plugin.version`: version string copied into generated artifacts
- `plugin.summary`: short product summary for generated manifests and listings

Notes:

- `plugin.id` is the canonical identity key for later emitters and review reports.
- `plugin.name` and `plugin.summary` are display-facing fields, not alternative identifiers.

### `authors`

Required fields:

- `authors`: non-empty array
- `authors[].name`: maintainer or author display name

Optional fields:

- `authors[].email`
- `authors[].url`

Notes:

- `authors` order is preserved in every emitted artifact.
- Optional author fields are copied when present and omitted when absent. Emitters must not invent `null` placeholders.

### `skills`

Required fields:

- `skills.public`: array of public skills

Required fields when `skills.public[]` entries exist:

- `skills.public[].id`: stable public skill identifier
- `skills.public[].path`: repo-relative path to the shipped skill directory or file
- `skills.public[].summary`: short public description used in manifests and listings

Notes:

- `skills.public` may be an empty array for a bootstrap fixture.
- Empty objects inside `skills.public` are invalid.
- `skills.public[].id` must be unique within the array.
- `skills.public[].path` must be repo-relative so generated outputs do not become a source of truth.
- In v1, public skills are platform-neutral. A declared public skill applies to every enabled platform target.
- Per-skill platform divergence is out of scope for contract version `1`.

### `targets`

Required fields:

- `targets.platforms.codex.enabled`
- `targets.platforms.claude.enabled`
- `targets.marketplaces.codex.enabled`
- `targets.marketplaces.claude.enabled`

Notes:

- Every target must be declared explicitly as enabled or disabled.
- Missing target declarations are treated as contract ambiguity.
- Explicit `false` means "skip this output intentionally", not "infer later".

### `release`

Required fields:

- `release.stage`: current release stage string such as `draft`
- `release.review_required`: boolean gate for release review

Notes:

- Task 1 freezes the field shape, not the full release policy.
- Later review rules may constrain allowed `release.stage` values without changing the canonical shape.

## Deterministic Invariants

Task 1 freezes these invariants so later emitters and reviewers do not invent behavior:

- Every emitted artifact reuses the same canonical `plugin.id`, `plugin.name`, and `plugin.version`.
- Every emitted listing reuses `plugin.summary`.
- `authors` order is preserved.
- `skills.public` order is preserved.
- A platform manifest is emitted if and only if its `targets.platforms.<platform>.enabled` flag is `true`.
- A marketplace artifact is emitted if and only if its `targets.marketplaces.<marketplace>.enabled` flag is `true`.
- `release-review.json` is always emitted because it is the canonical review artifact for the spec itself, not a platform target.
- `target.platform`, `target.kind`, and `listing.platform` are constant discriminators derived from the chosen output artifact, not extra canonical spec fields.

## Expected Outputs

Task 1 freezes both the output set and the exact logical fields each artifact must expose.

These are logical compiler outputs, not a claim that the final platform-native JSON field names are already fully normalized.

### Codex Manifest

- Artifact: `.codex-plugin/plugin.json`
- Emission rule: emit when `targets.platforms.codex.enabled == true`
- Required logical fields:
  - `plugin.id`
  - `plugin.name`
  - `plugin.version`
  - `plugin.summary`
  - `authors[].name`
  - `authors[].email?`
  - `authors[].url?`
  - `skills.public[].id`
  - `skills.public[].path`
  - `skills.public[].summary`
  - `target.platform = "codex"`
  - `target.kind = "manifest"`

### Claude Manifest

- Artifact: `.claude-plugin/plugin.json`
- Emission rule: emit when `targets.platforms.claude.enabled == true`
- Required logical fields:
  - `plugin.id`
  - `plugin.name`
  - `plugin.version`
  - `plugin.summary`
  - `authors[].name`
  - `authors[].email?`
  - `authors[].url?`
  - `skills.public[].id`
  - `skills.public[].path`
  - `skills.public[].summary`
  - `target.platform = "claude"`
  - `target.kind = "manifest"`

### Codex Marketplace Entry

- Artifact: `codex-marketplace.json`
- Emission rule: emit when `targets.marketplaces.codex.enabled == true`
- Required logical fields:
  - `plugin.id`
  - `plugin.name`
  - `plugin.version`
  - `listing.platform = "codex"`
  - `listing.name = plugin.name`
  - `listing.summary = plugin.summary`
  - `listing.authors[].name`
  - `listing.authors[].email?`
  - `listing.authors[].url?`
  - `listing.skills.public[].id`
  - `listing.skills.public[].summary`
  - `release.marketplace = "codex"`
  - `release.stage`
  - `release.review_required`

### Claude Marketplace Entry

- Artifact: `claude-marketplace.json`
- Emission rule: emit when `targets.marketplaces.claude.enabled == true`
- Required logical fields:
  - `plugin.id`
  - `plugin.name`
  - `plugin.version`
  - `listing.platform = "claude"`
  - `listing.name = plugin.name`
  - `listing.summary = plugin.summary`
  - `listing.authors[].name`
  - `listing.authors[].email?`
  - `listing.authors[].url?`
  - `listing.skills.public[].id`
  - `listing.skills.public[].summary`
  - `release.marketplace = "claude"`
  - `release.stage`
  - `release.review_required`

### Release Review Report

- Artifact: `release-review.json`
- Emission rule: always emit
- Required logical fields:
  - `plugin.id`
  - `plugin.name`
  - `plugin.version`
  - `targets.platforms.codex = "emit" | "skip"`
  - `targets.platforms.claude = "emit" | "skip"`
  - `targets.marketplaces.codex = "emit" | "skip"`
  - `targets.marketplaces.claude = "emit" | "skip"`
  - `status.stage = release.stage`
  - `status.review_required = release.review_required`
  - `status.ready`
  - `findings[]`

Required fields when `findings[]` entries exist:

- `findings[].code`
- `findings[].severity`
- `findings[].message`
- `findings[].target`

Notes:

- `status.ready` is a derived boolean owned by later review gates.
- `findings[].severity` allowed values in v1: `error`, `warning`, `info`
- `findings[].target` points to a canonical dotted field path or emitted artifact name.
- For the minimal checked-in fixtures, the expected `findings` value is `[]`.

## Canonical Mapping Rules

The minimal contract must map to outputs without guessing:

- `plugin.id`, `plugin.name`, `plugin.version`, and `plugin.summary` are copied into every emitted artifact that exposes plugin identity or listing metadata.
- `authors` is copied into manifest authors and marketplace listing authors.
- Manifest skill inventory copies `skills.public[].id`, `skills.public[].path`, and `skills.public[].summary`.
- Marketplace listing skill inventory projects public skills to `id` and `summary` only, and intentionally omits repo-internal `path`.
- `targets.platforms.*.enabled` decides whether a Codex or Claude manifest is emitted.
- `targets.marketplaces.*.enabled` decides whether a Codex or Claude marketplace artifact is emitted.
- `release.stage` maps to marketplace release metadata and `status.stage` in the release review report.
- `release.review_required` maps to marketplace release metadata and `status.review_required` in the release review report.
- `release-review.json` uses target flags to classify each target as `emit` or `skip`.
- No output shape may require reading a platform-specific manifest as an input authority.

## Fixture Set

Task 1 uses checked-in fixtures to freeze both positive and negative paths:

- `plugin.spec.yaml`: root example for this repository with all four target families explicitly enabled
- `tests/fixtures/minimal-plugin-spec.yaml`: smallest valid neutral fixture with no public skills
- `tests/fixtures/mixed-target-plugin-spec.yaml`: valid fixture proving one public skill plus explicit disabled targets
- `tests/fixtures/invalid-plugin-spec-missing-target.yaml`: invalid fixture proving that omitted target declarations are rejected
- `tests/fixtures/invalid-plugin-spec-public-skill-missing-fields.yaml`: invalid fixture proving that incomplete public skill inventory is rejected

Expected output classification for the positive fixtures:

- `plugin.spec.yaml`: emit `.codex-plugin/plugin.json`, `.claude-plugin/plugin.json`, `codex-marketplace.json`, `claude-marketplace.json`, and `release-review.json`
- `tests/fixtures/minimal-plugin-spec.yaml`: emit `.codex-plugin/plugin.json`, `.claude-plugin/plugin.json`, `codex-marketplace.json`, `claude-marketplace.json`, and `release-review.json`
- `tests/fixtures/mixed-target-plugin-spec.yaml`: emit `.codex-plugin/plugin.json`, `codex-marketplace.json`, and `release-review.json`; skip `.claude-plugin/plugin.json` and `claude-marketplace.json`

## Validation Rules

Task 1 is considered valid when all of the following are true:

1. All positive fixtures parse as YAML.
2. Every positive fixture contains the required top-level sections.
3. Every required nested field is present in every positive fixture.
4. `authors` is always a non-empty array.
5. `skills.public` is always present and always an array.
6. If a `skills.public[]` entry exists, it includes `id`, `path`, and `summary`, and `id` values are unique.
7. Scalar types are fixed: `spec_version` is an integer, string fields stay strings, and `enabled` plus `review_required` stay booleans.
8. Every positive fixture has one exact emitted-output set determined from explicit target flags alone.
9. Negative fixtures fail validation for the intended reason.

## Passing Validation Path

Use ad hoc validation commands until dedicated scripts exist:

```bash
ruby <<'RUBY'
require "yaml"

POSITIVE = [
  "plugin.spec.yaml",
  "tests/fixtures/minimal-plugin-spec.yaml",
  "tests/fixtures/mixed-target-plugin-spec.yaml",
]

EXPECTED_OUTPUTS = {
  "plugin.spec.yaml" => [
    ".codex-plugin/plugin.json",
    ".claude-plugin/plugin.json",
    "codex-marketplace.json",
    "claude-marketplace.json",
    "release-review.json",
  ],
  "tests/fixtures/minimal-plugin-spec.yaml" => [
    ".codex-plugin/plugin.json",
    ".claude-plugin/plugin.json",
    "codex-marketplace.json",
    "claude-marketplace.json",
    "release-review.json",
  ],
  "tests/fixtures/mixed-target-plugin-spec.yaml" => [
    ".codex-plugin/plugin.json",
    "codex-marketplace.json",
    "release-review.json",
  ],
}

def fetch_required(data, path, file)
  value = path.split(".").reduce(data) { |cur, key| cur.is_a?(Hash) ? cur[key] : nil }
  abort("#{file}: missing #{path}") if value.nil?
  value
end

def classify_outputs(data)
  outputs = ["release-review.json"]
  outputs << ".codex-plugin/plugin.json" if data.dig("targets", "platforms", "codex", "enabled")
  outputs << ".claude-plugin/plugin.json" if data.dig("targets", "platforms", "claude", "enabled")
  outputs << "codex-marketplace.json" if data.dig("targets", "marketplaces", "codex", "enabled")
  outputs << "claude-marketplace.json" if data.dig("targets", "marketplaces", "claude", "enabled")
  outputs.sort
end

POSITIVE.each do |file|
  data = YAML.load_file(file)
  abort("#{file}: missing top-level keys") unless %w[spec_version plugin authors skills targets release].all? { |k| data.key?(k) }
  abort("#{file}: spec_version must be an integer") unless data["spec_version"].is_a?(Integer)

  %w[
    plugin.id
    plugin.name
    plugin.version
    plugin.summary
    release.stage
    release.review_required
    targets.platforms.codex.enabled
    targets.platforms.claude.enabled
    targets.marketplaces.codex.enabled
    targets.marketplaces.claude.enabled
  ].each { |path| fetch_required(data, path, file) }

  %w[plugin.id plugin.name plugin.version plugin.summary release.stage].each do |path|
    value = fetch_required(data, path, file)
    abort("#{file}: #{path} must be a string") unless value.is_a?(String)
  end

  %w[
    release.review_required
    targets.platforms.codex.enabled
    targets.platforms.claude.enabled
    targets.marketplaces.codex.enabled
    targets.marketplaces.claude.enabled
  ].each do |path|
    value = fetch_required(data, path, file)
    abort("#{file}: #{path} must be boolean") unless value == true || value == false
  end

  authors = fetch_required(data, "authors", file)
  abort("#{file}: authors must be a non-empty array") unless authors.is_a?(Array) && !authors.empty?
  authors.each_with_index do |author, index|
    abort("#{file}: authors[#{index}] must be a map") unless author.is_a?(Hash)
    abort("#{file}: authors[#{index}].name missing") if author["name"].nil? || author["name"].to_s.empty?
    abort("#{file}: authors[#{index}].name must be a string") unless author["name"].is_a?(String)
  end

  skills = fetch_required(data, "skills.public", file)
  abort("#{file}: skills.public must be an array") unless skills.is_a?(Array)
  seen_ids = {}
  skills.each_with_index do |skill, index|
    abort("#{file}: skills.public[#{index}] must be a map") unless skill.is_a?(Hash)
    %w[id path summary].each do |field|
      abort("#{file}: skills.public[#{index}].#{field} missing") if skill[field].nil? || skill[field].to_s.empty?
    end
    abort("#{file}: skills.public[#{index}].id must be a string") unless skill["id"].is_a?(String)
    abort("#{file}: skills.public[#{index}].path must be a string") unless skill["path"].is_a?(String)
    abort("#{file}: skills.public[#{index}].summary must be a string") unless skill["summary"].is_a?(String)
    abort("#{file}: skills.public[#{index}].path must be repo-relative") if skill["path"].start_with?("/")
    abort("#{file}: duplicate public skill id #{skill["id"]}") if seen_ids[skill["id"]]
    seen_ids[skill["id"]] = true
  end

  actual_outputs = classify_outputs(data)
  expected_outputs = EXPECTED_OUTPUTS.fetch(file).sort
  abort("#{file}: output classification mismatch #{actual_outputs.inspect} != #{expected_outputs.inspect}") unless actual_outputs == expected_outputs
end

puts "positive fixtures: ok"
RUBY

ruby <<'RUBY'
require "yaml"

def fetch_required(data, path, file)
  value = path.split(".").reduce(data) { |cur, key| cur.is_a?(Hash) ? cur[key] : nil }
  raise "#{file}: missing #{path}" if value.nil?
  value
end

INVALID = [
  "tests/fixtures/invalid-plugin-spec-missing-target.yaml",
  "tests/fixtures/invalid-plugin-spec-public-skill-missing-fields.yaml",
]

INVALID.each do |file|
  data = YAML.load_file(file)
  raise "#{file}: spec_version must be an integer" unless data["spec_version"].is_a?(Integer)

  %w[
    spec_version
    plugin
    authors
    skills
    targets
    release
    plugin.id
    plugin.name
    plugin.version
    plugin.summary
    release.stage
    release.review_required
    targets.platforms.codex.enabled
    targets.platforms.claude.enabled
    targets.marketplaces.codex.enabled
    targets.marketplaces.claude.enabled
  ].each { |path| fetch_required(data, path, file) }

  %w[plugin.id plugin.name plugin.version plugin.summary release.stage].each do |path|
    value = fetch_required(data, path, file)
    raise "#{file}: #{path} must be a string" unless value.is_a?(String)
  end

  %w[
    release.review_required
    targets.platforms.codex.enabled
    targets.platforms.claude.enabled
    targets.marketplaces.codex.enabled
    targets.marketplaces.claude.enabled
  ].each do |path|
    value = fetch_required(data, path, file)
    raise "#{file}: #{path} must be boolean" unless value == true || value == false
  end

  skills = fetch_required(data, "skills.public", file)
  raise "#{file}: skills.public must be an array" unless skills.is_a?(Array)
  skills.each_with_index do |skill, index|
    %w[id path summary].each do |field|
      raise "#{file}: skills.public[#{index}].#{field} missing" if skill[field].nil? || skill[field].to_s.empty?
    end
  end

  abort("#{file}: expected validation failure")
rescue => error
  puts "#{file}: expected failure (#{error.message})"
end
RUBY
```

## Documented Failure Mode

The primary Task 1 failure modes are:

- target ambiguity
- incomplete public skill inventory

Concrete fixtures:

- `tests/fixtures/invalid-plugin-spec-missing-target.yaml`
- `tests/fixtures/invalid-plugin-spec-public-skill-missing-fields.yaml`

Concrete reasons:

- if `targets.marketplaces.claude.enabled` is omitted, the compiler cannot distinguish between "do not emit a Claude marketplace artifact" and "the author forgot to declare the Claude marketplace target"
- if a public skill entry omits `path` or `summary`, the compiler cannot emit deterministic manifest and listing entries without guessing

Those cases must be rejected before Task 2 registry work begins.
