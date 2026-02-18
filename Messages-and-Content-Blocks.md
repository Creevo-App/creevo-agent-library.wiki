# Messages and Content Blocks

CAL uses a structured message and content block system that abstracts over provider-specific formats.

Source: `src/CAL/message.py`, `src/CAL/content_blocks.py`

---

## Message

```python
class Message:
    def __init__(
        self,
        role: MessageRole,
        content: Union[str, List[ContentBlock]],
        usage: Optional[Dict] = None,
        metadata: Optional[Dict] = None,
    )
```

| Field | Type | Description |
|-------|------|-------------|
| `role` | `MessageRole` | Sender role |
| `content` | `str` or `List[ContentBlock]` | Message content |
| `usage` | `dict` | Token usage: `{prompt_tokens, completion_tokens, total_tokens}` |
| `metadata` | `dict` | Arbitrary metadata (e.g., `finish_reason`, `compressed`) |

### MessageRole

```python
class MessageRole(Enum):
    USER = "user"
    SYSTEM = "system"
    ASSISTANT = "assistant"
    TOOL_RESPONSE = "tool response"
```

### Cloning

`message.clone()` creates a deep copy — string content is shared (immutable), list content is cloned block by block, usage and metadata are deep copied.

---

## Content Blocks

All content blocks extend `ContentBlock` and implement:

- `claude_content_form()` — Returns Anthropic API format (dict)
- `gemini_content_form()` — Returns Gemini API format (`types.Part`)
- `to_dict()` / `from_dict()` — Serialization
- `clone()` — Deep copy

### TextBlock

```python
TextBlock(text: str)
```

Simple text content.

- **Anthropic**: `{"type": "text", "text": "..."}`
- **Gemini**: `types.Part.from_text(text="...")`

### ImageBlock

```python
ImageBlock(source: ImageSource)

ImageSource(type: str, media_type: str, data: str | bytes)
```

Image content with base64-encoded data.

- **Anthropic**: `{"type": "image", "source": {"type": "base64", "media_type": "image/png", "data": "..."}}`
- **Gemini**: `types.Part(inline_data=types.Blob(mime_type="...", data="..."))`

### ToolUseBlock

```python
ToolUseBlock(
    id: str,
    name: str,
    input: dict,
    thought: str = None,               # Gemini chain-of-thought
    thought_signature: str = None,      # Gemini thought signature
)
```

Represents an LLM's request to call a tool.

- **Anthropic**: `{"type": "tool_use", "id": "...", "name": "...", "input": {...}}`
- **Gemini**: `types.Part(function_call=types.FunctionCall(name="...", args={...}))` with optional `thought` and `thought_signature`

The `thought` and `thought_signature` fields are Gemini-specific for chain-of-thought reasoning. `thought_signature` may be `bytes` and is base64-encoded during serialization.

### ToolResultBlock

```python
ToolResultBlock(
    tool_use_id: str,
    content: Union[str, List[ContentBlock]],
    is_error: bool = False,
    name: str = None,
    metadata: dict = None,
)
```

Contains the result of a tool execution.

- **Anthropic**: `{"type": "tool_result", "tool_use_id": "...", "content": "...", "is_error": true/false}`
- **Gemini**: `types.Part(function_response=types.FunctionResponse(name="...", response={...}))` — Returns a list of parts; if content contains an `ImageBlock`, the image is appended as a separate inline_data part.

---

## ContentBlock.from_dict()

Static factory method for deserializing content blocks:

```python
block = ContentBlock.from_dict({"type": "text", "text": "hello"})  # → TextBlock
block = ContentBlock.from_dict({"type": "tool_use", ...})           # → ToolUseBlock
block = ContentBlock.from_dict({"type": "tool_result", ...})        # → ToolResultBlock
block = ContentBlock.from_dict({"type": "image", ...})              # → ImageBlock
```

Falls back to `TextBlock(text="")` for unknown types.
