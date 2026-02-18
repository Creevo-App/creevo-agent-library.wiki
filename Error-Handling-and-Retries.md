# Error Handling and Retries

CAL implements a unified retry system with exponential backoff for handling LLM errors, malformed responses, and missing tool calls.

Source: `src/CAL/agent.py`

---

## Retry State

The agent loop maintains two counters:

| Counter | Purpose | Reset condition |
|---------|---------|-----------------|
| `retries` | Total recoverable error budget (max 10) | Reset to 0 on successful tool use |
| `error_streak` | Consecutive error count for backoff delay | Reset to 0 on any successful LLM response |

Both counters are unified — any recoverable error (LLM exception, malformed call, no tool calls) increments `retries`. When `retries >= max_retries`, the agent stops.

---

## Backoff Formula

```python
delay = min(2 ** (error_streak - 1), 60)
```

| error_streak | Delay |
|-------------|-------|
| 1 | 1s |
| 2 | 2s |
| 3 | 4s |
| 4 | 8s |
| 5 | 16s |
| 6 | 32s |
| 7+ | 60s (capped) |

---

## Error Types

### LLM API Errors

When `llm.generate_content()` raises an exception:

1. `retries += 1`, `error_streak += 1`
2. If `retries < max_retries`: wait with backoff, then `continue`
3. If retries exhausted: raise `RuntimeError`

### MALFORMED_FUNCTION_CALL

When the LLM returns a `finish_reason` containing `"MALFORMED_FUNCTION_CALL"`:

1. `retries += 1`, `error_streak += 1`
2. If `retries < max_retries`: wait with backoff, then `continue` (does NOT add message to memory)
3. If retries exhausted: add message to memory, break with `error_malformed_function_call`

### MAX_TOKENS

When the LLM returns a `finish_reason` containing `"MAX_TOKENS"`:

- Message is added to memory.
- Loop breaks with `completed_max_tokens`.
- No retry — this is a graceful stop.

### No Tool Calls

When the LLM returns a response with no `ToolUseBlock` instances:

1. `retries += 1`
2. If `retries < max_retries`: add a USER prompt telling the LLM to continue using tools, increment iteration, `continue`
3. If retries exhausted: break with `completed_no_tools`

Note: `retries` is reset to `0` whenever a successful tool use is parsed. `error_streak` is NOT incremented for missing tool calls (it's only for API-level errors).

### Tool Not Found

When the LLM calls a tool name that isn't registered:

- Returns `ToolResultBlock(is_error=True, content="Error: Tool 'name' not found")`
- The loop continues — the LLM sees the error and can try again.

### Tool Execution Error

When a tool's function raises an exception:

- Caught by `_ToolImpl.execute()` and returned as `ToolResultBlock(is_error=True)`
- The loop continues.

---

## Tool Name Normalization

`_find_tool()` normalizes names by replacing hyphens with underscores before comparison. This accommodates LLMs that may return `my-tool` when the tool was registered as `my_tool`.

---

## Incomplete Conversation Cleanup

Before the agentic loop starts, `_cleanup_incomplete_conversation()` checks if the last message in history is an assistant message with tool calls but no following tool results. This can happen when conversation history was saved mid-execution. The incomplete message is removed to prevent Gemini sequence errors.
