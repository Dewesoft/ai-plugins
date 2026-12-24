# Dewesoft AI plugins

Plugins for using Dewesoft products from AI assistants such as Claude and Codex.

- [DewesoftE](plugins/dewesoft-e): find DewesoftE and openDAQ devices, read their signals and change their settings.

> **Not released yet.** You can install the DewesoftE plugin, but it won't work until its server is published.

## Install

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) first. The DewesoftE plugin needs it to run.

In Claude Code:

    /plugin marketplace add Dewesoft/ai-plugins
    /plugin install dewesoft-e@dewesoft-ai

For Codex, run this in a terminal, then enter `/plugins` in Codex and install `dewesoft-e`:

    codex plugin marketplace add Dewesoft/ai-plugins

Questions? Write to [support@dewesoft.com](mailto:support@dewesoft.com).

## License

[Apache License 2.0](LICENSE). It does not cover the Dewesoft name and logo, which are trademarks of Dewesoft.
