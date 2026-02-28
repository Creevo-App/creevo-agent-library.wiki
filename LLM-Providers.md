# LLM Providers

CAL supports multiple LLM providers through a common abstract interface. All providers implement `generate_content()` which accepts a system prompt, conversation history, and optional tools.

Source: `src/CAL/llm.py`

---

## LLM (Base Class)

```python
class LLM(ABC):
    def __init__(self, max_tokens: int, name: str, provider: str)

    @abstractmethod
    def generate_content(
        self,
        system_prompt: str,
        conversation_history: List[Message],
        tools: Optional[List[Tool]] = None,
    ) -> Message
```

All implementations return a `Message` with:
- `role = MessageRole.ASSISTANT`
- `content` — list of `TextBlock` and `ToolUseBlock` instances
- `usage` — dict with `prompt_tokens`, `completion_tokens`, `total_tokens`
- `metadata` — dict with `finish_reason` (if applicable)

---

## GeminiLLM

Google Gemini API via the `google-genai` SDK (v1alpha).

```python
GeminiLLM(
    api_key: str,                          # API key (falls back to GEMINI_API_KEY env var if None)
    model: str,                            # Model name (e.g., "gemini-3-flash-preview")
    max_tokens: int,                       # Max tokens for generation
    timeout_ms: int = 20_000,              # HTTP timeout in milliseconds
    thinking_level: Optional[str] = None,  # "minimal", "low", "medium", "high"
)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `api_key` | `str` | required | API key. Falls back to `GEMINI_API_KEY` env var if `None` |
| `model` | `str` | required | Model name (e.g., `"gemini-3-flash-preview"`, `"gemini-3-pro-preview"`) |
| `max_tokens` | `int` | required | Maximum output tokens |
| `timeout_ms` | `int` | `20000` | HTTP timeout in milliseconds |
| `thinking_level` | `str` | `None` | Extended thinking for Gemini models. Valid: `"minimal"`, `"low"`, `"medium"`, `"high"` |

### Gemini-specific behavior

- **API version**: Uses `v1alpha` via `HttpOptions(api_version="v1alpha")`.
- **Role mapping**: `USER` → `"user"`, `ASSISTANT` → `"model"`, `TOOL_RESPONSE` → `"user"`.
- **Consecutive message merging**: Messages with the same role have their parts merged into a single entry. This is required by Gemini's strict role alternation.
- **Tool format**: Tools are converted via `tool.gemini_input_form()` which returns `types.Tool(function_declarations=[...])`.
- **Function calls**: Parsed from `part.function_call` with optional `thought` and `thought_signature` fields for chain-of-thought.
- **Finish reasons**: Extracted from `candidate.finish_reason` as a string.
- **Debug mode**: Set `DEBUG_LLM_RESPONSE=true` env var to print requests and responses to stderr.

---

## AnthropicVertexLLM

Anthropic models via Google Cloud Vertex AI using the `anthropic` SDK.

```python
AnthropicVertexLLM(
    project_id: str,  # GCP project ID
    region: str,      # Vertex AI region (e.g., "global", "us-east5")
    model: str,       # Model name (e.g., "claude-opus-4-5@20251101")
    max_tokens: int,  # Max tokens for generation
)
```

### Anthropic-specific behavior

- **Role mapping**: `USER` → `"user"`, `ASSISTANT` → `"assistant"`, `TOOL_RESPONSE` → `"user"`.
- **Consecutive message merging**: Same as Gemini — messages with matching roles have their content parts merged.
- **Content formatting**: Uses `block.claude_content_form()` for Anthropic's content format.
- **Tool format**: Tools are passed via `tool.get_schema()` which returns Anthropic tool format.
- **Finish reason**: Extracted from `response.stop_reason`, converted to uppercase.
- **Usage mapping**: `input_tokens` → `prompt_tokens`, `output_tokens` → `completion_tokens`.

---

## Common Patterns

Both providers share these patterns:

1. **Consecutive message merging** — When two adjacent messages have the same role, their content parts are combined into one message. This handles cases where tool results (role: USER) follow a user prompt (also role: USER).

2. **Debug logging** — Both check `DEBUG_LLM_RESPONSE` env var and print request/response details to stderr.

3. **Usage tracking** — Both extract token counts into a normalized `{prompt_tokens, completion_tokens, total_tokens}` dict.
