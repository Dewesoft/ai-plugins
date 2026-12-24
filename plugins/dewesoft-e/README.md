# DewesoftE

Lets an AI assistant work with DewesoftE and other [openDAQ](https://opendaq.com) devices:

- find devices on your network and connect to them
- read signals, get statistics and plot them
- see and change properties, and add function blocks
- save and load configurations, and manage the files on a device
- search the openDAQ and DewesoftE documentation

## Requirements

- [uv](https://docs.astral.sh/uv/getting-started/installation/), which downloads and starts the server
- Windows (x64), macOS or Linux

You don't need a device to try it: openDAQ has a simulated one.

## Install in Claude Code

    /plugin install dewesoft-e --marketplace Dewesoft/ai-plugins

For other assistants, see the [repository](https://github.com/Dewesoft/ai-plugins#install).

## What runs where

The plugin starts [`dewesoft-e-mcp`](https://pypi.org/project/dewesoft-e-mcp/) on your computer, and that server
talks to the devices on your network directly. What the tools return, such as signal values, goes to the AI
assistant you use. Documentation searches are sent to a server run by Dewesoft, which passes the search text to a
cloud AI service to find matching pages.

## Before you use it on real equipment

The assistant can change settings on the devices it connects to. Deleting files on a device, uploading firmware,
overwriting local files and loading a configuration need your confirmation. With an assistant that can't ask for
it, they are refused instead.

## Try asking

- "Find the DewesoftE devices on my network and list their signals."
- "Read one second from AI 1 and give me the mean and RMS."
- "Add an FFT to this signal and show me the plot."
- "How do I read a signal in Python with openDAQ?"

## If the tools don't appear

Check that `uvx --version` works in a terminal, then restart the assistant. The first start downloads the server,
openDAQ and other packages, which can take longer than the assistant waits. This downloads them in advance:

    uvx --from dewesoft-e-mcp@1.0.0 python --version

Questions: [support@dewesoft.com](mailto:support@dewesoft.com)
