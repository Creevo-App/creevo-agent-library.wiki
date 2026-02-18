# Agent

The `Agent` class is the central orchestrator in CAL. It manages the agentic loop: calling the LLM, parsing tool calls, executing tools, and feeding results back until a stop condition is reached.

Source: `src/CAL/agent.py`

---

## Constructor

```python
Agent(
    llm: LLM,                          # Language model instance
    system_prompt: str,                 # System prompt
    max_calls: int,                     # Max tool call iterations
    max_tokens: int,                    # Max tokens for LLM generation
    memory: Memory,                     # Memory instance
    agent_name: str,                    # Name identifier
    tools: Optional[List[Tool]] = None, # Tools to register
    logger: Optional[Logger] = None,    # Optional logger
)
```

**On initialization:**

- Stores all parameters as instance attributes.
- Initializes a thread-safe `queue.Queue` (`_context_queue`) for context injection.
- Iterates over `tools` and calls `tool.bind_parent(self)` on any `SubAgentTool` instances (imported locally to avoid circular imports).
- If a `logger` is provided, logs metadata including `system_prompt` and `agent_name`.

---

## The Agentic Loop (`run_async`)

```python
async def run_async(self, user_prompt: str) -> Message
```

Returns the last `Message` produced by the LLM.

### Pre-loop setup

1. Asserts `max_calls > 0`.
2. Calls `_cleanup_incomplete_conversation()` to remove any dangling assistant message with tool calls that has no following tool results.
3. Initializes retry state:
   - `max_retries = 10` — total budget for all recoverable errors.
   - `retries = 0` — unified counter incremented on any recoverable error.
   - `error_streak = 0` — consecutive error counter, used solely for backoff delay. Reset to `0` on every successful LLM response.
4. Emits a `start` progress event.
5. Starts a logger trace (if logger present).
6. Adds the user prompt as a `USER` message to memory.

### Main loop (`while iteration < max_calls`)

**a. Drain context queue** — Collects all items from `_context_queue` (non-blocking). Appended to the last USER message if one exists, otherwise added as a new USER message. This avoids consecutive USER messages which violate Gemini's role alternation.

**b. Call LLM** — `llm.generate_content(system_prompt, memory.get_history(), tools)`. On exception: increments `retries` and `error_streak`, waits `min(2^(error_streak-1), 60)` seconds, retries. After `max_retries`, raises `RuntimeError`.

**c. Sync token count** — If `agent_message.usage` contains `prompt_tokens`, calls `memory.sync_token_count_from_llm_usage(prompt_tokens)` for accurate compression thresholds.

**d. Check finish reasons:**
- `MAX_TOKENS`: adds message to memory, breaks with `completed_max_tokens`.
- `MALFORMED_FUNCTION_CALL`: retries with exponential backoff. After `max_retries`, breaks with `error_malformed_function_call`.

**e. Reset error streak** — `error_streak = 0` after a successful response.

**f. Add message to memory.**

**g. Parse tool uses** — Extracts all `ToolUseBlock` instances from the message content.

**h. Handle no tool calls** — Increments `retries`, adds a USER prompt instructing the LLM to continue using tools. After `max_retries`, breaks with `completed_no_tools`. Resets `retries = 0` whenever a successful tool use is parsed.

**i. Execute tools** — Each tool is looked up via `_find_tool()`. Unknown tools return `ToolResultBlock(is_error=True)`.

**j. Check for stop** — If any tool use has `name == "stop"`, loop breaks after adding results.

**k. Add tool results to memory** — Wraps all `ToolResultBlock` in a `USER` message.

### Post-loop

- Sets final `workflow_status`.
- Emits `complete` progress event.
- Ends logger trace.
- Drains remaining `_context_queue` items to prevent leaking into subsequent calls.
- Returns `last_agent_message`.

---

## Stop Conditions

| Status | Trigger |
|--------|---------|
| `completed_stop` | The `stop` tool was called |
| `completed_max_iterations` | `iteration >= max_calls` |
| `completed_max_tokens` | LLM returned `MAX_TOKENS` finish reason |
| `completed_no_tools` | No tool calls after `max_retries` prompts |
| `error_malformed_function_call` | `MALFORMED_FUNCTION_CALL` persisted through `max_retries` |

---

## Sync Wrapper (`run`)

```python
def run(self, user_prompt: str) -> Message
```

Uses `asyncio.run()`. Raises `RuntimeError` if called from a running event loop — use `await agent.run_async(prompt)` instead.

---

## Context Injection (`push_context`)

```python
def push_context(self, context: str) -> None
```

Thread-safe method to inject context before the next LLM call. Context is merged into the existing last USER message when possible to maintain Gemini's role alternation requirement.

---

## Progress Events

JSON-encoded events emitted to stdout, prefixed with `__AGENT_PROGRESS__`:

```json
{
  "agent_name": "...",
  "event": "...",
  "message": "...",
  "detail": {},
  "timestamp": 1234567890.123
}
```

| Event | When |
|-------|------|
| `start` | Before the loop begins |
| `llm_start` | Before each LLM call |
| `llm_end` | After each successful LLM call |
| `tool_start` | Before executing tools |
| `tool_end` | After tools finish |
| `complete` | After the loop exits (always, via `finally`) |

---

## Tool Finding (`_find_tool`)

Normalizes names by replacing hyphens with underscores before comparison, accommodating LLMs that return tool names with hyphens.

---

## Additional Methods

- **`register_tool(tool)`** — Appends a tool after initialization.
- **`conversation_history`** (property) — Returns `memory.get_history()`.
