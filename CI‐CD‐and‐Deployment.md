# CI/CD and Deployment

SF RuleStudio uses GitHub Actions to verify changes and publish the Production, SIT, and UAT environments to GitHub Pages.

## Branch-to-environment mapping

| Environment | Branch | Published path |
|---|---|---|
| Production | `main` | `/` |
| SIT | `SIT` | `/sit/` |
| UAT | `UAT` | `/uat/` |

- [Production](https://rishabhpatel803.github.io/sf-rulestudio/)
- [SIT](https://rishabhpatel803.github.io/sf-rulestudio/sit/)
- [UAT](https://rishabhpatel803.github.io/sf-rulestudio/uat/)

## Workflow

The workflow is defined in `.github/workflows/ci.yml`.

### Verification

The `verify` job runs on pushes and pull requests. It currently:

1. Sets up Python 3.12 and Java 17.
2. Runs the Python unit test suite.
3. Downloads the PMD distribution identified by the repository's manifest and lock data.
4. Checks generated catalog metadata against that pinned distribution.
5. Runs native browser smoke tests.
6. Validates generated and supplied ruleset XML against the PMD XSD.
7. Executes PMD against the repository's test fixtures.

### Deployment

The `deploy` job runs only for push events and depends on successful verification. It checks out all three environment branches, assembles a single Pages artifact, places the main branch at the site root and the SIT/UAT branch content in their respective subdirectories, then deploys the artifact to GitHub Pages.

This means a push to any of the configured deployment branches can trigger a deployment after verification. The published artifact includes the current heads of all three branches at the time the workflow checks them out.

## Making a change

Follow the contribution workflow in [Contributing](Contributing.md). In general:

1. Make and test the change on a feature branch.
2. Open a pull request against `SIT`.
3. Wait for verification and review.
4. Merge through the repository's agreed promotion process.
5. Promote the reviewed change to UAT and Production using the team's branch workflow.

The exact promotion mechanism (merge, cherry-pick, or another controlled process) should be agreed by maintainers; do not assume that a successful SIT deployment automatically promotes the same commit to UAT or Production.

## GitHub Pages configuration

The repository's workflow uses the GitHub Pages artifact deployment actions. Confirm that the repository's Pages configuration is set to use **GitHub Actions** as its deployment source.

## Troubleshooting

- **Verification fails:** open the failed Actions run and inspect the first failing step; reproduce the relevant test locally where possible.
- **PMD download or checksum check fails:** confirm the pinned release URL and lock data before changing either.
- **Pages deployment fails:** inspect the deploy job permissions, Pages configuration, and the Actions log.
- **An environment looks stale:** check that the corresponding branch contains the expected commit and that the latest deployment run completed successfully.