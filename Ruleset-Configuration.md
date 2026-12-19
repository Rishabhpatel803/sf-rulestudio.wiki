# Ruleset Configuration

This page describes the configuration concepts exposed by the SF RuleStudio wizard.

## Languages

Choose one or more supported languages: Apex, Visualforce, and HTML. The active language selection controls which catalog categories and rules are available in the wizard.

## Categories and rules

Rules are grouped by language and PMD category. You can select or clear a category, then refine the selection at the individual-rule level. Review a rule's description and documentation reference before adding it to a team ruleset.

## Presets

The application includes three named starting presets:

- **Security Baseline**
- **Release Quality**
- **Strict Review**

Presets are defined in `repository/presets.json` and contain PMD rule references. They are a convenient initial selection, not an automatic recommendation for every Salesforce codebase. Review and tune the selection before enforcing it in CI.

## Priorities and properties

Each selected rule can carry a PMD priority and supported property overrides. Property metadata comes from the versioned catalog and can include type information, defaults, bounds, allowed values, and descriptions.

Use the provided validation feedback. Regex properties should be checked for compatibility with Java's regular-expression engine because PMD evaluates patterns in Java, not in the browser's JavaScript regex engine.

## Include and exclude patterns

The ruleset supports include and exclude patterns. Use these to scope the files analysed by PMD. Confirm the patterns against the paths and behaviour of your PMD runtime.

## Review and output

Before export, review the ruleset name, description, selected rules, priorities, properties, and path patterns. The application can generate:

- One combined ruleset XML file.
- Separate XML ruleset files for the selected languages.
- A JSON configuration export for the selected draft.

Generated XML is validated before it is offered for download. Store exported files in source control if they need to be shared with a team or used consistently in CI.

## Importing an existing PMD ruleset

The importer accepts a constrained subset of PMD ruleset XML for the catalog version. It checks the PMD ruleset namespace, XML well-formedness, supported attributes and element ordering, rule/category references, priorities, and supported property structures. It also applies input size and XML tree limits.

It does not promise to import every valid PMD ruleset. Unsupported constructs or references are rejected with an error so that unsupported configuration is not silently lost.

## Draft persistence

The wizard saves its working draft in browser storage. This is local to the browser profile and is not a cloud-synced team workspace. Export the JSON configuration or XML when you need to preserve or share a configuration.