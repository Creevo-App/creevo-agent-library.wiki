# Memory and Compression

CAL's memory system manages conversation history with automatic LLM-based compression for long-running agent tasks.

Source: `src/CAL/memory.py`, `src/CAL/compression.py`, `src/CAL/categorization.py`

---

## Memory (Base Class)

```python
class Memory(ABC):
    def add_message(self, message: Message)
    def get_history(self) -> List[Message]
    def compress(self)
    def clone(self) -> Memory
    def to_dict(self) -> Dict
    def to_json(self) -> str
    def from_dict(cls, payload, **kwargs) -> Memory
    def from_json(cls, data, **kwargs) -> Memory
    def sync_token_count_from_llm_usage(self, prompt_tokens: int)  # no-op by default
```

Custom Memory implementations must implement all abstract methods including `clone()` for subagent support.

---

## FullCompressionMemory

The primary memory implementation. Keeps the initial user prompt, summarizes middle turns using LLM-based compression, and keeps recent messages.

```python
FullCompressionMemory(
    summarizer_llm: LLM,                              # LLM for generating summaries
    max_tokens: int = 50000,                           # Token capacity threshold
    messages: Optional[List[Message]] = None,           # Pre-existing messages
    compression_config: Optional[CompressionConfig] = None,
    logger: Optional[Logger] = None,
    agent_name: Optional[str] = None,
    archiver: Optional[CompressionArchiver] = None,
)
```

### How compression works

1. **Trigger**: Compression runs when `_total_tokens > max_tokens` after adding a message.

2. **Token budget**: Calculates available space after accounting for system overhead (system prompt + tool schemas) and a response buffer (3,500 tokens).

3. **Breakpoint**: Iterates backwards from the most recent message, accumulating tokens until `keep_recent_tokens` is reached. Ensures the breakpoint doesn't split a tool_use/tool_result pair.

4. **Categorization**: `MessageCategorizer.categorize()` separates messages into tool calls, file reads, and text messages.

5. **Summarization**: The `summarizer_llm` is called with a text-only representation of messages to compress (avoiding Gemini's strict function call sequence requirements).

6. **Archival**: Full context (including complete tool inputs/outputs) is written to a file via `CompressionArchiver`.

7. **Replacement**: Memory becomes `[initial_message, summary_message, ...recent_messages]`.

8. **Token recalculation**: `_total_tokens` is re-estimated including `_system_overhead`.

### Token tracking

- **Estimation**: `~4 chars per token` for text content. Assistant messages use `completion_tokens` from usage data.
- **Sync**: `sync_token_count_from_llm_usage(prompt_tokens)` updates `_total_tokens` to match actual LLM usage and calculates `_system_overhead` (the fixed cost of system prompt + tool schemas).

### History injection

When archived context exists, `get_history()` injects a reference to the `history.md` index file into the compressed summary message, so the agent knows about available context files.

---

## CompressionConfig

```python
@dataclass
class CompressionConfig:
    keep_recent_tokens: int = 15000    # Recent tokens to keep uncompressed
    max_summary_tokens: int = 8000     # Max tokens for summary output
    preserve_tool_names: bool = True   # Include tool names in summary
    archive_tool_results: bool = True  # Archive full tool results
    archive_file_reads: bool = True    # Archive file read contents
    summary_style: str = "narrative"   # "narrative", "bullet", "structured"
    compression_ratio: float = 0.4     # Target compression ratio hint
```

---

## CompressionArchiver

Manages file-based archival in a session-specific temp directory (`/tmp/cal_memory_{agent_name}/`).

### Files created

- **`history.md`** — Index file listing all archived context files with summaries, tools used, and key files referenced.
- **`{filename}.md`** — Individual context files containing the full archived content (tool calls, file reads, detailed summaries).

### Methods

- `write_context_file(filename, content, ...)` — Writes a context file and updates the index.
- `has_archived_context()` — Returns `True` if any entries exist.
- `get_history_reference()` — Returns a formatted string for injection into conversation context.
- `cleanup()` — Removes the session directory and all files.
- `to_dict()` / `from_dict()` — Serialization for persistence.

---

## Serialization

Memory can be serialized to JSON for persistence across requests:

```python
# Save
state_json = memory.to_json()

# Restore
memory = FullCompressionMemory.from_json(
    data=state_json,
    summarizer_llm=summarizer_llm,
    logger=logger,
    agent_name="my-session",
)
```

**Note**: `_total_tokens` is intentionally not serialized because the synced count includes system prompt and tool schemas which may change. Token count is re-estimated from messages on restore. The Agent calls `sync_token_count_from_llm_usage()` after the first LLM call to restore accurate tracking.

---

## Cloning

`clone()` creates a deep copy with complete isolation:
- All messages are deep copied via `msg.clone()`.
- The archiver is NOT shared — each clone gets a fresh one.
- Token count is re-estimated (not copied) since the clone may have different system overhead.
