# ado2gh

[![Documentation](https://img.shields.io/badge/docs-GitBook-blue.svg)](https://n8-group.gitbook.io/ado2gh/)
[![License: BSL-1.1](https://img.shields.io/badge/License-BSL--1.1-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)

**Azure DevOps to GitHub migration tool** — Migrate repositories with full metadata preservation including Pipelines, Work Items, Service Connections, and user attribution.

## Planning a pilot?

Run `discover` first. Choose one typical repository and one with a complex pipeline, then compare the results before scheduling the next batch. Use [Shyftport’s free Azure DevOps to GitHub assessment](https://shyftport.dev/en/azure-devops-to-github-migration?utm_source=github&utm_medium=readme&utm_campaign=ado2gh) to scope the pilot.

For a quick count of large repositories in an Azure DevOps Services project, use the separate Shyftport readiness CLI with a Code Read token in `AZURE_DEVOPS_PAT`.

```sh
shyftport-readiness azure-devops "example/Project One" --output azure.md
```

[Install the Python CLI](https://github.com/n8group-oss/shyftport-migration-readiness#run-locally) · [Run the free GitHub Action](https://github.com/marketplace/actions/shyftport-gitlab-migration-readiness)

## Features

- **Terraform-inspired workflow**: `discover` -> `plan` -> `migrate` -> `validate`
- **Full metadata preservation**: Git history, branches, tags, YAML/classic pipelines
- **Project-aware**: Handles Azure DevOps projects as first-class entities
- **Work item tracking**: Migration of work items and boards
- **Service connections**: Inventory and mapping of service connections, variable groups, environments
- **Enterprise ready**: Supports GitHub Enterprise Cloud and Data Residency
- **Resilient**: Checkpoint/resume capability, rollback options

## Requirements

- Python >= 3.11
- Git and git-lfs available in PATH

## Installation

```bash
# Using pipx (recommended for CLI tools)
pipx install ado2gh

# Using pip
pip install ado2gh
```

## Setup

### Option 1: Interactive login (recommended)

```bash
# Run interactive setup -- prompts for Azure DevOps and GitHub credentials
ado2gh auth login

# Verify your setup
ado2gh auth status
```

### Option 2: Environment variables (CI/CD)

```bash
# Azure DevOps -- create a Personal Access Token at:
# https://dev.azure.com/{org}/_usersSettings/tokens
export ADO_PAT=your-pat-token
export ADO_ORGANIZATION=your-organization

# GitHub -- create a fine-grained PAT at:
# https://github.com/settings/personal-access-tokens/new
export GH_TOKEN=ghp_your-token
```

### Required permissions

**Azure DevOps PAT scopes**: Code (Read), Build (Read), Release (Read), Work Items (Read), Graph (Read), Project and Team (Read)

**GitHub PAT permissions**: Contents (write), Pull requests (write), Administration (write), Metadata (read)

## Quick Start

```bash
# 1. Discover your Azure DevOps organization
ado2gh discover --organization my-org --output inventory.json

# 2. Generate a migration plan
ado2gh plan --inventory inventory.json --target-org my-gh-org --output plan.json

# 3. Execute the migration
ado2gh migrate --plan plan.json

# 4. Validate the migration
ado2gh validate --migration mig_xxx
```

## Documentation

Full documentation is available at **[n8-group.gitbook.io/ado2gh](https://n8-group.gitbook.io/ado2gh/)**

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.

## Reporting Issues

- **Bug reports**: Use the [bug report template](https://github.com/n8group-oss/ado2gh/issues/new?template=bug_report.yml)
- **Feature requests**: Use the [feature request template](https://github.com/n8group-oss/ado2gh/issues/new?template=feature_request.yml)
- **Security vulnerabilities**: See [SECURITY.md](SECURITY.md) for responsible disclosure

## Contributing

Contributions are welcome! Please read our [Contributing Guide](CONTRIBUTING.md) before getting started.

## License

Business Source License 1.1 -- see [LICENSE](LICENSE) for details.

The license allows free use for any purpose except offering a competing migration service. After 4 years from each release, that version converts to Apache 2.0.
