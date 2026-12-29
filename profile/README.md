<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/arkwarden-io/.github/main/brand/logo-white.svg">
  <img alt="ArkWarden" src="https://raw.githubusercontent.com/arkwarden-io/.github/main/brand/logo-black.svg" width="240">
</picture>

# ArkWarden

ArkWarden makes cloud infrastructure and Terraform easier to bring under control. The tools are separate: use one, or several, each on its own. Everything is at [arkwarden.io](https://arkwarden.io).

## Products

| Product | What it does |
| --- | --- |
| [**Refactor**](https://github.com/arkwarden-io/arkwarden-refactor) | A GitHub Action that fixes Terraform or OpenTofu to best practice in your own CI and opens one pull request per concern. |
| [**Import**](https://github.com/arkwarden-io/arkwarden-import) | Imports existing AWS, Azure and Google Cloud resources into Terraform or OpenTofu code that reads as if it were written by hand. |
| [**Runbooks**](https://github.com/arkwarden-io/arkwarden-runbooks) | Generates architecture overviews, resource catalogues and runbooks from your Terraform and checks them against the code. Free to run on its own; AI-written prose is a paid option. |
| [**Graph**](https://github.com/arkwarden-io/arkwarden-graph) | A read-only graph of your cloud estate and Terraform that people and coding agents query with cited SQL. |
| [**Diagram**](https://github.com/arkwarden-io/arkwarden-diagram) | Turns a plain-English brief or a diagram into reviewed Terraform or OpenTofu for AWS, Azure and Google Cloud, and turns Terraform back into a diagram. |
| [**Blastmap**](https://github.com/arkwarden-io/arkwarden-blastmap) | Plots findings from any scanner (SARIF) on your architecture map and traces how each one spreads through the components it touches. Runs offline, as a command line tool or a GitHub Action. |

## Supporting projects

| Project | What it is |
| --- | --- |
| [Scan](https://github.com/arkwarden-io/arkwarden-scan) | A deterministic, model-free scanner for Terraform and OpenTofu: formatting, validation, linting, misconfiguration, policy and secret checks reported as one set of findings, from a command line or a GitHub Action. |
| [MCP](https://github.com/arkwarden-io/arkwarden-mcp) | An MCP server that brings ArkWarden Cloud findings and evidence into Claude Code, Cursor and Windsurf. |
| [Schema](https://github.com/arkwarden-io/arkwarden-schema) | The open JSON Schemas that name the kinds of thing in a cloud estate and its Terraform. |
| [Nomenclature](https://github.com/arkwarden-io/arkwarden-nomenclature) | Naming rules and abbreviations for Terraform resource types, taken from the cloud vendors' own documentation. |
| [arkwarden](https://github.com/arkwarden-io/arkwarden) | A small launcher: `arkwarden <tool>` runs the installed `arkwarden-<tool>`. |
| [Packages](https://github.com/arkwarden-io/arkwarden-packages) | Shared TypeScript packages, published to npm as `@arkwarden/*`. |

## Licences

The engines (Import, Refactor, Scan, Diagram, Graph, Blastmap, Runbooks and MCP) are AGPL-3.0-only. The schemas, Nomenclature and the launcher are Apache-2.0. Each repository's `LICENSE` is the authority.

## Help and security

- Questions and bugs: open an issue in the repository concerned. [SUPPORT.md](https://github.com/arkwarden-io/.github/blob/main/SUPPORT.md) says where to ask and how quickly we reply.
- Security: report vulnerabilities privately, never in a public issue. See [SECURITY.md](https://github.com/arkwarden-io/.github/blob/main/SECURITY.md).
- Contributing: [CONTRIBUTING.md](https://github.com/arkwarden-io/.github/blob/main/CONTRIBUTING.md). Conduct: [CODE_OF_CONDUCT.md](https://github.com/arkwarden-io/.github/blob/main/CODE_OF_CONDUCT.md).
