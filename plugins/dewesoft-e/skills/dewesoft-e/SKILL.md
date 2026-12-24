---
name: dewesoft-e
description: Working with DewesoftE and openDAQ data acquisition devices through the dewesoft-e-mcp server - finding and connecting devices, reading and plotting signals, changing properties, adding function blocks, saving configurations, managing files on a device, and writing openDAQ code. Use it whenever a task involves a DewesoftE or openDAQ device, or the openDAQ SDK.
compatibility: Needs the dewesoft-e-mcp server, which needs uv. Windows, macOS or Linux.
---

# DewesoftE and openDAQ devices

## When the tools are missing

The server starts with `uvx`, from [uv](https://docs.astral.sh/uv/getting-started/installation/). If its tools aren't
there, ask the user to check that `uvx --version` works in a terminal, then to restart the client. The first start
downloads the server and can take longer than the client waits: a restart then succeeds.

## Finding a signal

1. `create_instance`, once per session.
2. `list_available_devices`, then `connect_device` with a `connection_string` from the list. A device that isn't
   listed can still be reached if the user knows its address.
3. `get_topology` for the global IDs of the device's channels, signals and function blocks. Every other tool takes
   these IDs. Read them again after adding or removing anything.

With no device at hand, connect `daqref://device0`, a simulated one, and say that its data isn't real.

## Reading values

- For a level, a range or noise, use `read_signal_stats`. Use `read_signal` only when the samples themselves matter.
- Give values with their unit, from `get_signal_descriptor`, and name the device and signal they came from.
- When a reading looks wrong or doesn't come, look at `get_component_status` before blaming the sensor or the wiring.
- To show a signal, use the renderer function block. It opens a window on the user's computer.

## Changing a device

- `list_properties` first: names, allowed values and units differ between devices.
- Say what the value was and what it is now, so that the user can go back.
- Before a larger change, offer to `save_configuration`.

Deleting a file on a device, uploading firmware, overwriting a local file and loading a configuration need the
user's confirmation, asked by the client. Some clients can't ask, and the tool then refuses. Tell the user that, and
how to do the step by hand. Don't look for a way around the refusal, and don't suggest turning the check off unless
the user asks how.

## Writing openDAQ code

Find each class and method with `search_docs`, and open the page or source file with `read_document` when a passage
is cut short. Don't write calls from memory: names differ between openDAQ versions and between Python, C++ and C#.
Try the code's device settings on `daqref://device0` before the user's hardware.
