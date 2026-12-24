# Dewesoft AI plugins

Plugins that let AI assistants such as Claude and Codex work with Dewesoft products.

| Plugin | What it does |
|---|---|
| [`dewesoft-e`](plugins/dewesoft-e) | Work with DewesoftE and openDAQ devices: find and connect them, read signals, change settings, and search the documentation. |

> **Not released yet.** `dewesoft-e` starts a server, `dewesoft-e-mcp`, that isn't on PyPI yet. Until it is, the
> plugin installs but its tools don't start.

## Install

`dewesoft-e` needs [uv](https://docs.astral.sh/uv/getting-started/installation/).

**Claude Code**

    /plugin marketplace add Dewesoft/ai-plugins
    /plugin install dewesoft-e@dewesoft-ai

**Codex**

    codex plugin marketplace add Dewesoft/ai-plugins

Then enter `/plugins` in Codex and install `dewesoft-e` from there.

## Working on the plugins

Each plugin is a folder in `plugins/`. Its skills and `.mcp.json` are shared by all assistants; each assistant has a
manifest of its own, in `.claude-plugin/` and `.codex-plugin/`. The plugins are listed in
`.claude-plugin/marketplace.json` for Claude and `.agents/plugins/marketplace.json` for Codex.

- Skills name the tools as the server does, such as `connect_device`, without an assistant's prefix.
- The server's version is pinned in `.mcp.json` and in the plugin's README. Change both, and raise `version` in both
  manifests: without that, installed plugins don't update.

Check a change, then try it without installing:

    claude plugin validate . --strict
    claude plugin validate plugins/dewesoft-e --profile directory --strict
    claude --plugin-dir plugins/dewesoft-e
