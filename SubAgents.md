# SubAgents

SubAgents enable multi-agent delegation where a main agent spawns specialized sub-agents via tool calls. Each sub-agent has its own system prompt, tools, and LLM configuration.

Source: `src/CAL/subagent.py`

---

## @subagent Decorator

```python
from CAL import subagent, tool, GeminiLLM

@tool
async def review_file(path: str):
    """Review a file for issues."""
    return {"content": [{"type": "text", "text": "..."}], "metadata": {}}

@subagent(
    system_prompt="You are a code reviewer...",
    tools=[review_file],
    llm=GeminiLLM(api_key="...", model="gemini-3-flash-preview", max_tokens=8192),
    max_calls=5,
    max_tokens=50000,
)
async def code_reviewer(task: str):
    """Delegate code review to a specialized sub-agent."""
    pass  # Body unused — decorator handles execution
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `system_prompt` | `str` | required | System prompt for the sub-agent |
| `tools` | `List[Tool]` | required | Tools available to the sub-agent |
| `llm` | `LLM` | required | LLM instance (can be a different model) |
| `max_calls` | `int` | `10` | Max tool call iterations |
| `max_tokens` | `int` | `None` | Max tokens for memory (inherits from parent if None) |

The decorated function becomes a `SubAgentTool` instance. The function body is never executed — the decorator creates a tool that accepts a `task: str` parameter.

---

## How SubAgents Work

When the parent agent calls a subagent tool:

1. **Memory cloning** — `parent.memory.clone()` creates a deep copy of the parent's conversation history. The sub-agent starts with full context from the parent.

2. **Token budget** — Priority: explicit `max_tokens` > parent memory's `max_tokens` > parent agent's `max_tokens`.

3. **Agent name** — Set to `{parent_agent_name}_sub_{subagent_name}` for tracing and archival isolation.

4. **Archiver isolation** — Each clone gets its own `CompressionArchiver` to prevent state pollution.

5. **Logger hierarchy** — If the parent has a logger, `create_child_logger()` creates a nested span. The child logger is also set on the cloned memory so compression events log under the sub-agent.

6. **Execution** — A new `Agent` is created with the sub-agent's LLM, tools, and system prompt, then `run_async(task)` is called.

7. **Result filtering** — The sub-agent's final message content is filtered to only `TextBlock` instances (removes any trailing `ToolUseBlock` from hitting max calls).

---

## Parent Binding

SubAgentTools must be bound to a parent agent to access its memory and logger:

```python
# Automatic — happens in Agent.__init__
for tool in self.tools:
    if isinstance(tool, SubAgentTool):
        tool.bind_parent(self)
```

If `execute()` is called before binding, it returns `ToolResultBlock(is_error=True)`.

---

## Nesting

SubAgents can include other subagent tools in their tools list, enabling multi-level delegation. Each level gets its own memory clone, agent name suffix, and archiver.

---

## SubAgentTool Class

`SubAgentTool` extends `Tool` but bypasses `Tool.__init__()` — it doesn't wrap a callable function. Instead it implements `get_schema()`, `gemini_input_form()`, and `execute()` directly.

The tool schema always has a single required parameter:

```json
{
  "type": "object",
  "properties": {
    "task": {
      "type": "string",
      "description": "The task to delegate to the sub-agent"
    }
  },
  "required": ["task"]
}
```

---

## Circular Import Handling

`SubAgentTool` is defined in `subagent.py` which imports from `agent.py`. To avoid circular imports, `Agent.__init__` uses a local import:

```python
from .subagent import SubAgentTool
```
