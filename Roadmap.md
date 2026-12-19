# SF RuleStudio Roadmap

This roadmap is derived from the repository's currently open GitHub issues as reviewed on **19 December 2026**. It is a view of planned work, not a delivery commitment. Issue state and milestone assignments can change; GitHub Issues remains the source of truth.

- **Repository:** https://github.com/Rishabhpatel803/sf-rulestudio
- **Open issues reviewed:** 20
- **Milestone groups represented:** 1–4
- **Current application baseline:** PMD 7.25.0; Apex, Visualforce, and HTML

## Roadmap at a glance

| Phase | Theme | GitHub milestone ID | Issues |
|---|---|---:|---:|
| 1 | Core ruleset authoring experience | 1 | #21–#25 |
| 2 | PMD versioning, compatibility, and validation | 2 | #26–#30 |
| 3 | CI/CD and Salesforce analysis integrations | 3 | #31–#35 |
| 4 | Extensibility and team collaboration | 4 | #36–#40 |

> **Milestone naming note:** The repository issue records expose milestone IDs (1–4), but their titles and descriptions were not available through the connected GitHub issue data. This document therefore references the milestone IDs and does not invent milestone names. Use the repository's [Milestones page](https://github.com/Rishabhpatel803/sf-rulestudio/milestones) to see their current titles, due dates, and progress.

---

## Phase 1 — Core ruleset authoring experience

**GitHub milestone ID:** `1`  
**Goal:** Make it easier to bring an existing ruleset into RuleStudio, discover rules, refine configurations, and preserve work between sessions.

### Planned work

- [ ] [#21 — Import existing PMD XML files](https://github.com/Rishabhpatel803/sf-rulestudio/issues/21)  
  Import an existing PMD XML ruleset so users can inspect and continue editing a current configuration instead of rebuilding it manually.

- [ ] [#22 — Ruleset comparison](https://github.com/Rishabhpatel803/sf-rulestudio/issues/22)  
  Compare two rulesets and highlight differences in selected rules and settings before users adopt or share changes.

- [ ] [#23 — Rule search and advanced filtering](https://github.com/Rishabhpatel803/sf-rulestudio/issues/23)  
  Improve catalog discovery with search and advanced filters so users can find rules relevant to their codebase and policy.

- [ ] [#24 — Save configurations locally](https://github.com/Rishabhpatel803/sf-rulestudio/issues/24)  
  Allow users to save and restore RuleStudio configurations locally between sessions.

- [ ] [#25 — Reset rules to official defaults](https://github.com/Rishabhpatel803/sf-rulestudio/issues/25)  
  Provide a clear way to restore customized rules to their official default settings.

### Suggested completion criteria

- Existing supported PMD XML can be imported without silently dropping unsupported configuration.
- Users can understand the differences between two configurations before replacing one.
- Search and filters work across the supported catalog metadata.
- Saved configurations can be restored reliably in the same browser environment.
- Reset actions clearly distinguish restoring one rule from resetting a larger selection.

---

## Phase 2 — PMD versioning, compatibility, and validation

**GitHub milestone ID:** `2`  
**Goal:** Make ruleset output safer and more predictable across PMD versions, with compatibility information and repeatable runtime verification.

### Planned work

- [ ] [#26 — PMD version selection](https://github.com/Rishabhpatel803/sf-rulestudio/issues/26)  
  Let users choose the PMD version their ruleset targets so the catalog and configuration reflect the version used by their project.

- [ ] [#27 — XML schema validation](https://github.com/Rishabhpatel803/sf-rulestudio/issues/27)  
  Validate generated PMD XML against the relevant schema and present actionable validation errors.

- [ ] [#28 — Deprecated rule identification](https://github.com/Rishabhpatel803/sf-rulestudio/issues/28)  
  Make deprecated rules visible in the catalog and configured rulesets so users can identify rules that need review.

- [ ] [#29 — Version-specific rule compatibility](https://github.com/Rishabhpatel803/sf-rulestudio/issues/29)  
  Show whether rules are available and compatible with the selected PMD version.

- [ ] [#30 — Automated PMD runtime testing](https://github.com/Rishabhpatel803/sf-rulestudio/issues/30)  
  Run automated checks against the PMD runtime to verify that generated rulesets can actually be consumed by PMD.

### Suggested completion criteria

- Each selectable PMD version resolves to its own verified catalog and metadata.
- Rules unavailable in the selected version are clearly identified and cannot be exported as if supported.
- Deprecated status is visible in selection, review, and export workflows.
- Generated XML is checked against the schema appropriate to the selected PMD version.
- CI executes generated rulesets with the matching PMD runtime and representative fixtures.

---

## Phase 3 — CI/CD and Salesforce analysis integrations

**GitHub milestone ID:** `3`  
**Goal:** Help teams move from creating a ruleset to consistently running code analysis in their delivery pipelines.

### Planned work

- [ ] [#31 — GitHub Actions configuration generator](https://github.com/Rishabhpatel803/sf-rulestudio/issues/31)  
  Generate a GitHub Actions workflow that runs code analysis using a RuleStudio ruleset.

- [ ] [#32 — Salesforce Code Analyzer configuration support](https://github.com/Rishabhpatel803/sf-rulestudio/issues/32)  
  Support Salesforce Code Analyzer configuration so Salesforce teams can prepare analyzer settings for their projects.

- [ ] [#33 — CI/CD integration templates](https://github.com/Rishabhpatel803/sf-rulestudio/issues/33)  
  Provide reusable pipeline templates for running configured code analysis in CI/CD systems.

- [ ] [#34 — Azure DevOps pipeline templates](https://github.com/Rishabhpatel803/sf-rulestudio/issues/34)  
  Provide Azure DevOps pipeline templates for Salesforce code analysis and configured rulesets.

- [ ] [#35 — Custom quality gate configuration](https://github.com/Rishabhpatel803/sf-rulestudio/issues/35)  
  Let teams define quality-gate requirements so pipeline outcomes reflect project-specific standards.

### Suggested completion criteria

- Generated pipeline examples identify prerequisites, runtime versions, and expected repository paths.
- Templates are documented and tested against representative sample projects.
- Salesforce Code Analyzer settings are clearly distinguished from PMD-only configuration.
- Quality gates have explicit, understandable pass/fail rules and configurable thresholds.
- Generated CI files are previews/downloads; users remain in control of adding them to their repositories.

---

## Phase 4 — Extensibility and team collaboration

**GitHub milestone ID:** `4`  
**Goal:** Extend RuleStudio beyond its current built-in PMD catalog and make configurations easier to reuse across teams.

### Planned work

- [ ] [#36 — ESLint support for LWC](https://github.com/Rishabhpatel803/sf-rulestudio/issues/36)  
  Add ESLint support for Lightning Web Components so teams can configure linting for LWC code alongside other analysis.

- [ ] [#37 — Custom XPath rule builder](https://github.com/Rishabhpatel803/sf-rulestudio/issues/37)  
  Provide a builder for custom XPath-based PMD rules for project-specific analysis needs.

- [ ] [#38 — Custom PMD rules support](https://github.com/Rishabhpatel803/sf-rulestudio/issues/38)  
  Let users add and configure custom PMD rules alongside the built-in catalog.

- [ ] [#39 — Shareable ruleset configurations](https://github.com/Rishabhpatel803/sf-rulestudio/issues/39)  
  Allow users to share and reuse ruleset configurations across teammates or projects.

- [ ] [#40 — Additional static analysis engines](https://github.com/Rishabhpatel803/sf-rulestudio/issues/40)  
  Extend RuleStudio to configure additional static analysis engines beyond its current engine support.

### Suggested completion criteria

- Custom rules are validated and clearly separated from versioned built-in catalog entries.
- XPath authoring includes validation and clear compatibility guidance.
- Shared configurations have a documented format and a deliberate import/export workflow.
- Any sharing mechanism makes its privacy and hosting model explicit.
- Additional engines use a clear integration model without weakening engine-specific validation.

---

## Cross-cutting engineering priorities

These concerns apply across all phases:

1. **Compatibility first:** Keep rule metadata tied to explicit engine and version information.
2. **Safe imports and exports:** Validate user-provided data and generated configuration; fail clearly when content is unsupported.
3. **Test the real tools:** Where possible, verify generated configuration using the actual analysis runtime, not only string or schema checks.
4. **Accessible workflow:** Continue keyboard, focus, responsive layout, labeling, and assistive-technology improvements. WCAG 2.2 AA is the project's stated design target, not a claim of certification.
5. **Keep the app maintainable:** Prefer the existing lightweight HTML, CSS, and vanilla JavaScript architecture unless a proposed capability justifies a different approach.
6. **Document compatibility:** State supported versions, limitations, prerequisites, and known gaps alongside each new capability.

## How priorities should be interpreted

The four phases follow the milestone grouping already assigned to the open issues. They are not independent release promises. Within each milestone, maintainers should prioritize based on user impact, technical dependencies, implementation effort, and feedback.

Some work has natural dependencies:

- PMD version selection (#26) should inform compatibility indicators (#29), deprecated-rule handling (#28), and version-matched runtime tests (#30).
- Ruleset import (#21) and comparison (#22) provide a useful foundation for configuration reuse and sharing (#39).
- CI templates (#31, #33, #34) should build on validated configuration output and explicit quality-gate behaviour (#35).
- Additional engines (#40) should follow a stable engine integration model, informed by the Salesforce Code Analyzer (#32) and ESLint for LWC (#36) work.

## Suggesting changes

The roadmap is expected to evolve with user feedback and implementation findings. Before proposing a new item, search the [open issues](https://github.com/Rishabhpatel803/sf-rulestudio/issues?q=is%3Aissue+is%3Aopen) for an existing request. Then open a [feature request](https://github.com/Rishabhpatel803/sf-rulestudio/issues/new/choose) with the user problem, expected behaviour, and relevant examples.

For the authoritative current status, use the [GitHub Issues](https://github.com/Rishabhpatel803/sf-rulestudio/issues) and [Milestones](https://github.com/Rishabhpatel803/sf-rulestudio/milestones) pages.
