# Development

This directory explains how to set up, validate, and maintain Hemiciclo.

## Setup and validation

Hemiciclo has no application code yet. Clone the repository with Git and use
Node.js 24 for the documentation check. No package installation is needed.
After editing documentation, run `node operations/repo-canon.mjs check` to
check links and indexes.

Use an authenticated GitHub CLI (`gh`) for issue and pull request work, as
the [contribution guidelines](../../CONTRIBUTING.md) describe. Scriptorium
picks up labelled issues.

Run `git diff --check` before opening a pull request. The required `PR metadata`
check validates pull request titles and descriptions. The `Issue contracts`
workflow validates specification and implementation ticket bodies and their
readiness labels whenever an issue or its comments change.
