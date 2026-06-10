# MedVault Developer Documentation

This repository contains the developer documentation and architecture guides for the MedVault healthcare platform. The docs are built with [MkDocs](https://www.mkdocs.org/) using the [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) theme.

## Prerequisites

- Python 3.9 or later
- pip

## Running Locally

Install the dependencies:

```bash
pip install mkdocs-material
```

Start the development server:

```bash
mkdocs serve
```

The docs will be available at [http://localhost:8000](http://localhost:8000). The server supports hot-reload, so any changes you make to the Markdown files will be reflected immediately in the browser.

## Building for Production

To generate the static site:

```bash
mkdocs build
```

The output will be written to the `site/` directory.

## Contributing Documentation

1. Create a feature branch from `main`.
2. Add or edit Markdown files under the `docs/` directory.
3. If you add a new page, register it in the `nav` section of `mkdocs.yml`.
4. Preview your changes locally with `mkdocs serve`.
5. Open a pull request. The CI pipeline will build a preview deployment automatically.
6. Get at least one approval from the docs team before merging.

### Writing Guidelines

- Use plain language. Avoid jargon where possible; define it where unavoidable.
- Include code examples for any API or configuration reference.
- Mark any content that deals with PHI handling with an admonition block:
  ```markdown
  !!! warning "PHI Handling"
      This section describes operations that involve Protected Health Information.
      Follow the guidelines in the [Security Architecture](docs/architecture/security.md) document.
  ```
- Keep pages focused on a single topic. Prefer many short pages over a few long ones.

## Repository Structure

```
mkdocs.yml              # MkDocs configuration
docs/
  index.md              # Welcome page
  architecture/         # System architecture documentation
  getting-started/      # Onboarding and setup guides
  api/                  # API reference documentation
  compliance/           # HIPAA and regulatory compliance
  runbooks/             # Operational runbooks
  adr/                  # Architecture Decision Records
```

## License

Internal use only. All content is proprietary to MedVault Health, Inc.
