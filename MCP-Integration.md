# MCP Integration

CAL supports the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) for connecting to external tool servers. MCP is an optional dependency.

Source: `src/CAL/mcp.py`

---

## Installation

```bash
pip install "creevo-agent-library[mcp] @ git+https://github.com/Creevo-App/creevo-agent-library.git"
```

---

## Quick Start

```python
from CAL import Agent, GeminiLLM, StopTool, FullCompressionMemory
from CAL.mcp import connect_mcp_server, disconnect_mcp_tools

# Connect to an MCP server — returns List[MCPTool]
mcp_tools = await connect_mcp_server(
    command="npx",
    args=["-y", "@upstash/context7-mcp"]
)

# Use MCP tools like any other tool
agent = Agent(
    llm=llm,
    system_prompt="You are a helpful assistant.",
    max_calls=10,
    max_tokens=4096,
    memory=memory,
    agent_name="mcp-agent",
    tools=[StopTool(), *mcp_tools],
)

result = await agent.run_async("What does React useEffect do?")

# Clean up when done
await disconnect_mcp_tools(mcp_tools)
```

---

## API Reference

### `connect_mcp_server(command, args, env) -> MCPToolList`

Starts an MCP server subprocess, initializes the session, lists available tools, and returns them as `MCPTool` instances.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `command` | `str` | required | Command to start the server (e.g., `"npx"`) |
| `args` | `List[str]` | `None` | Arguments for the command |
| `env` | `Dict[str, str]` | `None` | Environment variables |

Returns an `MCPToolList` (a `list` subclass that retains a reference to the connection).

### `disconnect_mcp_tools(tools) -> None`

Disconnects all unique MCP server connections found in the tool list. Safe to call with mixed tool lists (non-MCP tools are silently ignored). Deduplicates connections so each server is disconnected only once.

---

## Architecture

### MCPServerConnection

Manages the lifecycle of a single MCP server subprocess via `AsyncExitStack`:

- `connect()` — Starts the subprocess and initializes the MCP session.
- `list_tools()` — Lists available tools from the server.
- `call_tool(name, arguments)` — Executes a tool on the server.
- `disconnect()` — Closes the connection. Handles Jupyter notebook edge cases where cancel scopes may be in different async tasks.

### MCPTool

Wraps a single MCP server tool as a CAL `Tool`. Follows the same pattern as `SubAgentTool` — bypasses `Tool.__init__()` and implements `get_schema()`, `gemini_input_form()`, and `execute()` directly.

All `MCPTool` instances from one `connect_mcp_server()` call share the same `MCPServerConnection`.

### Schema Cleaning

MCP tool schemas may contain keys that Gemini's `FunctionDeclaration` rejects (e.g., `$schema`, `$ref`). The `_clean_schema()` function recursively strips unsupported keys while preserving nested `properties`, `items`, `anyOf`, and `additionalProperties`.

### Content Mapping

MCP results are mapped to CAL content blocks:

| MCP Type | CAL Block |
|----------|-----------|
| `text` | `TextBlock` |
| `image` | `ImageBlock` |
| `resource` | `TextBlock` (with resource text or URI) |

Errors from the MCP server are returned as `ToolResultBlock(is_error=True)`.

---

## Optional Import

MCP exports are conditionally available in `CAL.__init__`:

```python
try:
    from .mcp import MCPTool, MCPServerConnection, connect_mcp_server, disconnect_mcp_tools, MCPToolList
except ImportError:
    pass  # MCP extras not installed
```

Import from `CAL.mcp` directly for guaranteed access when the `[mcp]` extra is installed.
