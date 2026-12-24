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

## License

Licensed under the [Apache License 2.0](LICENSE). The Dewesoft name and logo are trademarks of Dewesoft and are not
covered by it.
