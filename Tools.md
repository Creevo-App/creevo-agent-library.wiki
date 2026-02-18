# Tools

Tools are async functions that agents can call during execution. CAL provides a `@tool` decorator for defining custom tools, a `StopTool` for terminating the agent loop, and support for subagents and MCP tools.

Source: `src/CAL/tool.py`

---

## Tool (Base Class)

```python
class Tool(ABC):
    def __init__(self, function: Callable, is_read_tool: bool = False)

    @abstractmethod
    async def execute(self, **kwargs) -> ToolResultBlock

    def get_schema(self) -> dict          # Anthropic format
    def gemini_input_form(self)           # Gemini format
```

The base class extracts the function name, docstring, and type hints to auto-generate a JSON schema for the tool's parameters.

---

## @tool Decorator

```python
@tool
async def my_function(param1: int, param2: str):
    """Description of my function."""
    return {
        "content": [{"type": "text", "text": f"Result: {param1}"}],
        "metadata": {}
    }
```

### With options

```python
@tool(is_read_tool=True)
async def read_file(path: str):
    """Read a file from disk."""
    content = open(path).read()
    return {
        "content": [{"type": "text", "text": content}],
        "metadata": {}
    }
```

### Return format

Tools must return a dict with:
- **`content`** — List of content blocks: `[{"type": "text", "text": "..."}]` or `[{"type": "image", "data": "..."}]`
- **`metadata`** — Dict of arbitrary metadata (passed through to `ToolResultBlock.metadata`)

The `is_read_tool` flag is used by the compression system to categorize file-reading tool calls separately for archival.

### Schema generation

Type hints are automatically converted to JSON Schema:

| Python Type | JSON Schema |
|-------------|-------------|
| `str` | `{"type": "string"}` |
| `int` | `{"type": "integer"}` |
| `float` | `{"type": "number"}` |
| `bool` | `{"type": "boolean"}` |
| `list` | `{"type": "array"}` |
| `List[str]` | `{"type": "array", "items": {"type": "string"}}` |
| `dict` | `{"type": "object"}` |
| `Optional[X]` | schema of `X` |

Parameters without default values are marked as `required`.

---

## StopTool

A built-in tool that signals the agent to stop execution.

```python
from CAL import StopTool

agent = Agent(
    ...,
    tools=[StopTool(), my_tool]
)
```

When the LLM calls the `stop` tool, the agent loop breaks with status `completed_stop`. The tool returns a simple `"STOP"` string as its result.

Every agent should include `StopTool()` in its tool list so the LLM can signal completion.

---

## Dual Schema Support

Each tool supports two schema formats:

- **`get_schema()`** — Returns Anthropic tool format: `{"name", "description", "input_schema"}`
- **`gemini_input_form()`** — Returns Gemini format: `types.Tool(function_declarations=[...])`

This allows the same tool definitions to work with both `GeminiLLM` and `AnthropicVertexLLM`.

---

## Error Handling

If a tool raises an exception during execution, it's caught by `_ToolImpl.execute()` and returned as `ToolResultBlock(is_error=True, content="Error executing tool_name: ...")`. The agent loop continues, allowing the LLM to recover or try a different approach.

If a tool name isn't found in the registry, `Agent._execute_tools()` returns `ToolResultBlock(is_error=True, content="Error: Tool 'name' not found")`.
