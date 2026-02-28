# Logging

CAL provides an abstract `Logger` interface with two implementations: `MaximLogger` (Maxim AI) and `LangSmithLogger` (LangSmith via OpenTelemetry).

Source: `src/CAL/logger.py`

---

## Logger (Base Class)

```python
class Logger(ABC):
    def start_trace(self, name: str, user_prompt: str) -> Optional[str]
    def end_trace(self, output: str, metadata: Dict) -> None
    def log_llm_response(self, message, iteration, model, provider, start_time, end_time)
    def log_tool_response(self, tool_use, result, start_time, end_time)
    def log_metadata(self, metadata: Dict) -> None
    def flush(self, timeout_millis: int = 5000) -> None
    def shutdown(self) -> None
    def create_child_logger(self, name: str, agent_name: str = None) -> Logger
    def end_child(self) -> None
```

---

## MaximLogger

Production-ready logger for [Maxim AI](https://www.getmaxim.ai/).

```python
from CAL.logger import MaximLogger

logger = MaximLogger(agent_name="my-agent")
```

### Required environment variables

- `MAXIM_API_KEY` — API key for Maxim
- `MAXIM_LOG_REPO_ID` — Log repository ID (not the repository name)

### Features

- **Session management**: Creates a Maxim session per agent for proper session linking in the UI.
- **Trace hierarchy**: Each `agent.run_async()` call creates a trace within the session.
- **LLM spans**: Logs LLM interactions with model info, token usage, and content.
- **Tool spans**: Logs tool executions with input, output, and error status.
- **Sub-agent spans**: `create_child_logger()` creates nested spans for sub-agent execution. Child loggers log under a `subagent_{name}` wrapper span.
- **Graceful shutdown**: Prevents duplicate shutdown calls, properly ends traces/sessions/client.

### Child logger behavior

Child loggers created via `create_child_logger()`:
- Do NOT manage their own trace — they log under the parent's trace via `_parent_span`.
- `start_trace()` is a no-op (just stores user_prompt).
- `end_trace()` is a no-op.
- `shutdown()` calls `end_child()` to end the wrapper span.

---

## LangSmithLogger

Logger using OpenTelemetry for [LangSmith](https://smith.langchain.com/).

```python
from CAL.logger import LangSmithLogger

logger = LangSmithLogger(project_name="my-project")
```

### Required environment variables

- `LANGSMITH_API_KEY` — API key for LangSmith
- `LANGSMITH_ENDPOINT` — API endpoint (defaults to `https://api.smith.langchain.com`)

### Implementation

Uses `opentelemetry` with OTLP HTTP exporter to send spans to LangSmith's OTEL endpoint. Creates spans for:
- **Root span**: The agent run trace
- **LLM spans**: With `langsmith.span.kind = "LLM"`, model info, token usage
- **Tool spans**: With `langsmith.span.kind = "TOOL"`, input/output, error status

**Note**: The `LangSmithLogger` has a `TODO: This is broken` comment — `create_child_logger()` currently returns `self` (stub implementation).

---

## Integration with Agent

The logger is passed to the `Agent` constructor:

```python
agent = Agent(
    llm=llm,
    system_prompt="...",
    max_calls=250,
    max_tokens=4096,
    memory=memory,
    agent_name="my-session",
    tools=[StopTool()],
    logger=logger,  # Optional
)
```

The Agent:
1. Calls `logger.log_metadata()` with system_prompt and agent_name on init.
2. Calls `logger.start_trace()` at the start of `run_async()`.
3. Calls `logger.log_llm_response()` after each LLM call with timing data.
4. Calls `logger.log_tool_response()` after each tool execution with timing data.
5. Calls `logger.end_trace()` in the `finally` block with final output and status.

---

## Integration with Memory

`FullCompressionMemory` also accepts a logger. When compression runs, it logs a synthetic `memory_compression` tool call/result span with:
- Messages compressed count
- Compression duration
- Summary length
- Archive file path
