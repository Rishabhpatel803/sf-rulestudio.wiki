# Getting Started

This guide walks through generating a PMD ruleset with SF RuleStudio and running it against a Salesforce project.

## 1. Open the application

Open [SF RuleStudio Production](https://rishabhpatel803.github.io/sf-rulestudio/). The application runs in your browser.

## 2. Choose the analysis languages

Start the ruleset-generation wizard and select one or more supported languages:

- **Apex**
- **Visualforce**
- **HTML**

The catalog is currently pinned to PMD 7.25.0. See [PMD Catalog](PMD-Catalog.md).

## 3. Choose a starting point

You can start with an individual selection, a preset, or the supplied Apex ruleset.

| Starting point | Intended use |
|---|---|
| Security Baseline | A focused starting selection covering selected Apex and Visualforce security rules |
| Release Quality | A selection combining unit-test, performance, and security checks |
| Strict Review | A more demanding selection that adds complexity and design checks |
| Apply Apex ruleset | Loads the priorities and properties from the repository's supplied Apex PMD ruleset |

Presets are starting selections, not a guarantee that every project should enforce every selected rule. Review the choices against your team's coding standards and existing findings.

## 4. Review categories and rules

Use category selection to add or remove groups of rules. Review individual rules and their descriptions before including them. Select only the languages you intend to scan.

## 5. Configure the ruleset

In the Configure step, review each selected rule's priority and supported properties. Use the property descriptions and defaults as guidance. Invalid property values and patterns should be corrected before export.

You can also define include and exclude patterns and provide a ruleset name and description.

## 6. Review and export

Review the selected rules and generated XML. Depending on the chosen output mode, download one combined ruleset or separate XML files by language. The application also offers a JSON configuration export.

Keep the exported files in source control with your Salesforce project so local development and CI use the same reviewed configuration.

## 7. Run PMD

Install a compatible Java runtime and PMD 7.25.0, then place the combined exported file (for example, `salesforce-ruleset.xml`) in your project root. From that directory, run:

```sh
pmd check --dir force-app --rulesets salesforce-ruleset.xml --format text
```

Replace `force-app` with the directory containing the source you want to analyse. If you exported separate files, pass the relevant ruleset file or files to PMD.

For repeatable results, use the same PMD version as the catalog used to create the ruleset.

## Import an existing ruleset

The wizard can import compatible PMD ruleset XML. The importer validates the document and only accepts supported PMD references and structures. Unsupported XML constructs, unknown rules, and invalid settings are rejected rather than silently ignored.

See [Ruleset Configuration](Ruleset-Configuration.md) for the supported configuration workflow.