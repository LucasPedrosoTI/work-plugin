# work

Claude Code plugin with reusable commands and skills for day-to-day software work: commits, issues, merge requests / pull requests, and end-to-end issue delivery.

## Install

From git:

```bash
claude plugin marketplace add https://github.com/LucasPedrosoTI/work-plugin.git
claude plugin install work@work-local
```

Keep the `.git` suffix when the installer expects a git URL. A plain `https://` address may be read as a direct link to a `marketplace.json` file.

Or from a local checkout:

```bash
claude plugin marketplace add ~/src/work-plugin
claude plugin install work@work-local
```

Both use the marketplace name `work-local`, so pick one.

To try it for one session only: `claude --plugin-dir ~/src/work-plugin`.

## Contents

- Commands (`/work:<name>`): `commit`, `commit-and-push`, `create-issue-simple`, `open-mr`, `review-mr-simple`, `work-issue-simple`
- Skills: `work-issue`
- Optional MCP: `mysql` (point `MYSQL_MCP_DIR` at a checkout of [mysql-mcp-server](https://github.com/LucasPedrosoTI/mysql-mcp-server))

## Prerequisites

- mysql MCP (optional): [`uv`](https://docs.astral.sh/uv/) and a checkout of `mysql-mcp-server` (default `~/src/mysql-mcp-server`, override with `MYSQL_MCP_DIR`). Connections live in that checkout's `connections.toml`; this plugin stores no credentials.
- Issue and forge commands: an Atlassian / Jira MCP (or equivalent) and a GitLab or GitHub MCP/CLI, which this plugin does not include

## Updating

Edit files in a checkout of this repo, bump `version` in `.claude-plugin/plugin.json`, push, then:

```bash
claude plugin marketplace update work-local
claude plugin update work@work-local
```
