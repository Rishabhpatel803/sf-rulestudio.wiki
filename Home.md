# SF RuleStudio Wiki

Welcome to the documentation for **SF RuleStudio**, a browser-based builder for Salesforce PMD rulesets.

SF RuleStudio helps Salesforce teams select PMD rules, configure priorities and supported properties, preview the resulting XML, and export a ruleset that can be version-controlled and used locally or in CI.

**Live application:** [SF RuleStudio](https://rishabhpatel803.github.io/sf-rulestudio/)

## Documentation

| Page | What you'll find |
|---|---|
| [Getting Started](Getting-Started.md) | Create your first ruleset and run PMD |
| [Architecture](Architecture.md) | Application structure and how the modules fit together |
| [PMD Catalog](PMD-Catalog.md) | Supported PMD version, rule coverage, and catalog provenance |
| [Ruleset Configuration](Ruleset-Configuration.md) | Languages, presets, priorities, properties, patterns, import, and export |
| [CI/CD and Deployment](CI-CD-and-Deployment.md) | Verification workflow and Production/SIT/UAT Pages deployment |
| [Local Development](Local-Development.md) | Run and test the project locally |
| [Contributing](Contributing.md) | Contribution workflow and review expectations |
| [Roadmap](Roadmap.md) | Areas for future improvement; proposals, not commitments |

## At a glance

- **Application:** static HTML, CSS, and vanilla JavaScript; no application server or account is required.
- **Languages:** Apex, Visualforce, and HTML.
- **Pinned PMD catalog:** 7.25.0.
- **Catalog size:** 76 rules (70 Apex, 3 Visualforce, 3 HTML).
- **Persistence:** the editable draft is stored in the browser; it is not synchronized to a cloud account.
- **Output:** PMD ruleset XML, with optional JSON configuration export.

## Environments

| Environment | Branch | URL |
|---|---|---|
| Production | `main` | [Open Production](https://rishabhpatel803.github.io/sf-rulestudio/) |
| SIT | `SIT` | [Open SIT](https://rishabhpatel803.github.io/sf-rulestudio/sit/) |
| UAT | `UAT` | [Open UAT](https://rishabhpatel803.github.io/sf-rulestudio/uat/) |

The deployment workflow verifies the repository before publishing the combined GitHub Pages site.

## Project links

- [Source repository](https://github.com/Rishabhpatel803/sf-rulestudio)
- [Issues and feature requests](https://github.com/Rishabhpatel803/sf-rulestudio/issues)
- [Pull requests](https://github.com/Rishabhpatel803/sf-rulestudio/pulls)
- [GitHub Actions](https://github.com/Rishabhpatel803/sf-rulestudio/actions)
- [Contributing guide](../../CONTRIBUTING.md)
- [Accessibility statement](../../ACCESSIBILITY.md)
- [Security policy](../../SECURITY.md)
- [Code of Conduct](../../CODE_OF_CONDUCT.md)

## How to use this documentation

Start with [Getting Started](Getting-Started.md) if you want to generate a ruleset. Read [Architecture](Architecture.md) and [Local Development](Local-Development.md) if you plan to work on the code. Contributors should read [Contributing](Contributing.md) before opening a pull request.