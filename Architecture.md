# Architecture

SF RuleStudio is a static browser application built with HTML, CSS, and native JavaScript modules. It has no application backend. The browser loads versioned JSON metadata, manages the user's draft, and generates downloadable PMD XML.

## Design overview

```text
index.html
  ├── HTML interface
  ├── assets/css/
  └── assets/js/
       ├── catalog.js      Load manifest, presets, and versioned rule metadata
       ├── state.js        Draft state, selections, validation, and persistence
       ├── wizard.js       Wizard flow and browser UI interactions
       ├── import.js       Validate and import compatible PMD XML
       ├── pmd-xml.js      Generate PMD ruleset XML
       ├── properties.js   Validate configurable property values
       ├── export.js       Download and copy generated content
       └── words.js        Wizard step labels and display text

repository/
  ├── manifest.json
  ├── manifest.lock.json
  ├── presets.json
  └── pmd/<version>/
       ├── catalog.json
       ├── apex/
       ├── visualforce/
       ├── html/
       └── upstream/

scripts/                    Catalog generation and verification helpers
tests/                      Python and browser tests plus fixtures
.github/workflows/ci.yml    Verification and GitHub Pages deployment
```

This is a conceptual map of the main responsibilities; consult the source tree for the authoritative current file list.

## Runtime data flow

1. The catalog module reads `repository/manifest.json` to determine the available PMD versions and default version.
2. It loads the corresponding versioned catalog and the preset definitions.
3. The wizard builds the interface from the loaded metadata.
4. The state module maintains the editable draft, validates it, and persists it in browser storage.
5. The importer parses compatible PMD XML and maps supported rule references and settings into the draft.
6. The XML generator validates the draft and serializes a PMD ruleset document.
7. The export module provides browser-based downloads and clipboard operations.

## Separation of concerns

- **Application code** controls interaction and validation.
- **Catalog data** describes the rules and their properties for a specific PMD version.
- **Presets** provide named starting selections without hard-coding rule definitions into the wizard.
- **Build and verification scripts** keep generated metadata tied to a pinned upstream PMD distribution.
- **Tests** exercise catalog integrity, browser behaviour, XML validity, and PMD execution against fixtures.

## Browser and persistence model

The application is client-side. A user's working draft is held in browser storage; it is not a server-side profile and is not automatically shared across browsers or devices. Export a configuration or generated XML and commit it to source control when you need a durable, team-shared artifact.

## Security considerations

The XML importer applies size, structure, namespace, element-count, and supported-attribute checks. It rejects document type and entity declarations. Property and ruleset state is validated before XML generation. These checks reduce unsafe or ambiguous input handling but should not be interpreted as a security certification.

## Extending the application

Prefer metadata-driven changes when adding rules or supported properties. Keep PMD-version-specific facts in the versioned catalog rather than duplicating them in UI code. Update tests and documentation whenever supported behaviour changes.