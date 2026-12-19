# Local Development

SF RuleStudio is a static browser application. You can work on the HTML, CSS, JavaScript, catalog data, scripts, and tests without a Node.js build step.

## Prerequisites

For the full repository verification workflow, install:

- Python 3.12
- Java 17
- Google Chrome (for the browser smoke-test script)
- A compatible PMD 7.25.0 distribution for manual PMD checks

The CI workflow downloads and verifies the pinned PMD distribution automatically.

## Run the application locally

Serve the repository root with a local HTTP server, then open the local address in a browser. For example, with Python:

```sh
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

Use a local HTTP server rather than opening `index.html` directly from the filesystem, because the application loads ES modules and JSON catalog resources using browser fetch requests.

## Run tests

Run the Python test suite from the repository root:

```sh
python -m unittest discover -s tests
```

The browser smoke-test script and PMD/XSD checks are also run by the GitHub Actions workflow. See [CI/CD and Deployment](CI-CD-and-Deployment.md) for the current sequence.

## Build or verify catalog metadata

The catalog scripts are in `scripts/`. The CI workflow uses the pinned PMD distribution and checks the generated catalog against it. When changing catalog data, follow the update process in [PMD Catalog](PMD-Catalog.md) and run the same verification path as CI.

## Development guidelines

- Keep the application lightweight and use the existing native HTML/CSS/JavaScript approach.
- Keep PMD-version-specific information in versioned repository data.
- Validate user-provided configuration before using it to generate XML.
- Add or update tests for behavioural changes.
- Keep documentation aligned with actual supported behaviour.
- Avoid adding dependencies without a clear technical reason.

## Before submitting

Run the relevant tests, inspect the generated XML, and follow the checklist in the repository's [Contributing guide](../../CONTRIBUTING.md).