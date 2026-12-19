# PMD Catalog

SF RuleStudio uses versioned PMD metadata so that rule references and property information correspond to a known PMD release.

## Current catalog

| Item | Value |
|---|---|
| Engine | PMD |
| Catalog version | 7.25.0 |
| Apex rules | 70 |
| Visualforce rules | 3 |
| HTML rules | 3 |
| Total | 76 |

The catalog includes deprecated rules where they are present in the upstream PMD distribution. Check each rule's metadata and upstream documentation before adopting it in a team policy.

## Source files

- `repository/manifest.json` declares the default PMD version and available versions.
- `repository/manifest.lock.json` pins the upstream distribution URL and checksum information used by the build/verification process.
- `repository/pmd/7.25.0/catalog.json` contains the normalized rule metadata used by the application.
- `repository/pmd/7.25.0/` contains version-specific source ruleset and upstream metadata files used by the project.

The catalog metadata includes rule identifiers, language, category, description, message, priority, deprecation status, documentation reference, examples, tags, and configurable property metadata.

## Supported languages

- **Apex** — Salesforce Apex source.
- **Visualforce** — Visualforce markup.
- **HTML** — HTML markup.

The catalog's current counts describe the rules included by this application for PMD 7.25.0; they are not a claim that every PMD rule or every PMD release is supported.

## Presets and Apex policy

Preset selections are stored separately in `repository/presets.json`. The supplied presets are:

- **Security Baseline**
- **Release Quality**
- **Strict Review**

The **Apply Apex ruleset** action loads the priorities and properties from the repository's supplied Apex ruleset for the selected catalog version. Review the resulting selections and settings before exporting.

## Updating the catalog

Catalog updates should be generated from the intended upstream PMD distribution, not edited by hand without verification.

A typical update should:

1. Confirm the target PMD release and its distribution artifact.
2. Update the manifest and lock information consistently.
3. Generate or check the versioned catalog using the repository scripts.
4. Review rule additions, removals, deprecations, references, and property metadata.
5. Run the automated tests and the full CI verification workflow.
6. Update this page and other documentation when the supported version or counts change.

Use the repository's CI workflow as the source of truth for the checks required by the current implementation.