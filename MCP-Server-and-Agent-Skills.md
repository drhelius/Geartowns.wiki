Geartowns includes an **MCP server**. MCP, the [Model Context Protocol](https://modelcontextprotocol.io/introduction), is a standard way for AI agents such as Claude Code and Codex to use outside tools. Through it, an agent can load games, run and stop the emulation, read memory, set breakpoints, look at the hardware and take screenshots, while you watch in the Geartowns window.

This page is an overview. The full setup instructions and the list of tools are in the [MCP readme](https://github.com/drhelius/Geartowns/blob/main/MCP_README.md).

## What an Agent Can Do

Once the server is set up, you ask the agent in plain words. For example:

- "Load the CD image at /path/to/game.cue."
- "Show me the 80386 registers and the current mode."
- "Set a breakpoint at CS:2140 and step through the next 5 instructions."
- "List the visible sprites and show me sprite 120."
- "Find where this game keeps the player's lives in RAM, then freeze it."
- "Run 600 frames and list the functions that used the most CPU cycles."

The tools cover execution control, the CPU and its descriptor tables, memory, [breakpoints](Debugger#breakpoints), disassembly, symbols, the trace logger, the profiler, the emulated hardware, the drives, the controllers, screenshots, video recording, save states and rewind. The server also gives the agent documentation about the FM Towns hardware.

The server runs alongside the normal app. You can keep playing and debugging in the window, and both see the same machine.

## Setting It Up

Install Geartowns first, and set up the FM Towns firmware. See [Installation](Installation) and [Firmware](Firmware).

The quickest way is the **Geartowns plugin**, which sets up the server and installs the agent skills in one step. It finds Geartowns on its own. See the [plugin requirements](https://github.com/drhelius/agent-plugins#requirements).

In Claude Code:

```bash
claude plugin marketplace add drhelius/agent-plugins
claude plugin install geartowns@drhelius
```

In Codex:

```bash
codex plugin marketplace add drhelius/agent-plugins
codex plugin add geartowns@drhelius
```

In GitHub Copilot CLI:

```bash
copilot plugin marketplace add drhelius/agent-plugins
copilot plugin install geartowns@drhelius
```

You can also add the server by hand. The agent then starts Geartowns with `--mcp-stdio`. For example, in Claude Code:

```bash
claude mcp add --transport stdio --scope user geartowns -- /path/to/geartowns --mcp-stdio
```

On macOS, the path is `/Applications/Geartowns.app/Contents/MacOS/geartowns`.

## Transports

The server talks to the agent in one of two ways:

- **STDIO**, the recommended one: the agent starts Geartowns and talks to it through its standard input and output. Use `--mcp-stdio`.
- **HTTP**: Geartowns runs on its own, and the agent connects to it at `http://127.0.0.1:7777/mcp`. Use `--mcp-http`, or use **Debug → MCP Server → Start HTTP Server** in a running app. To listen on an address other than the local one, the server needs a token. See the [MCP readme](https://github.com/drhelius/Geartowns/blob/main/MCP_README.md).

Add `--headless` together with `--mcp-stdio` or `--mcp-http` to run without a window, for example on a server. See [Command Line](Command-Line#other-options).

Starting the server keeps the saved **Debug → Enable** setting, so an agent can play a game in the normal window. The debugger opens when the agent needs it, for example to pause, step or set a breakpoint. It then stays on, also the next time you open Geartowns, until you turn it off.

While the server runs, **Pause When Inactive** doesn't pause the game when the window loses focus.

## Agent Skills

**Agent skills** are instructions that teach an agent how to use the Geartowns tools well for a task. Geartowns has two:

- **geartowns-debugging**: debugging games, tracing code, breakpoints, inspecting the hardware and reverse engineering.
- **geartowns-romhacking**: creating cheats, searching memory, changing data, translating text and patching games.

The plugin installs them. You can also install them with:

```bash
npx skills add drhelius/geartowns
```

See the [skills readme](https://github.com/drhelius/Geartowns/blob/main/skills/README.md) for details.

## MCP Bundles

Some MCP clients install servers from **MCP bundles**, `.mcpb` files that package Geartowns with its server configuration. They are on the [releases page](https://github.com/drhelius/Geartowns/releases), and in the [MCP Registry](https://registry.modelcontextprotocol.io/).
