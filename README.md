# Embra CLI

The command-line client for [Embra](https://embra.cloud/en/), app and PostgreSQL hosting for developers and small teams in Vietnam. This repository holds the README; signed releases are in [cli-releases](https://github.com/embra-labs/cli-releases/releases).

## Install

Linux and macOS, amd64 and arm64:

```bash
curl -fsSL https://console.embra.cloud/install.sh | sh
```

The script installs `embra` into `~/.local/bin` without sudo. It always checks the sha256 of the download, and also checks the minisign signature when minisign is installed. See [Install the CLI](https://docs.embra.cloud/en/cli/cai-dat/) for the public key, options and uninstall steps.

## First deploy

```bash
embra login   # opens the browser to approve
embra up      # deploy the current directory to the dev environment
```

You need an Embra account: sign in to the [console](https://console.embra.cloud/) with a GitHub account at least 30 days old to get a free 14-day trial. Production waits for an Owner or Admin to approve by default.

## AI agents

`embra mcp` runs an MCP server so agents such as Claude Code can build and propose deploys. See [MCP](https://docs.embra.cloud/en/huong-dan/mcp/).

## Links

- [Commands](https://docs.embra.cloud/en/cli/lenh/)
- [Exit codes and JSON](https://docs.embra.cloud/en/cli/exit-code-va-json/)
- [Pricing](https://embra.cloud/en/pricing/)
- [Tiếng Việt](https://docs.embra.cloud/cli/cai-dat/)

Questions: [hello@embra.cloud](mailto:hello@embra.cloud).
