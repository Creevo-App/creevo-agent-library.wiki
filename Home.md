# CAL - Creevo Agent Library

CAL is a Python library for building agentic AI applications. It provides LLM abstraction, tool management, multi-agent delegation, and conversation memory with compression.

**Package:** `creevo-agent-library` | **Python:** 3.10-3.13 | **License:** MIT

---

## Installation

```bash
pip install creevo-agent-library
```

With MCP support:

```bash
pip install "creevo-agent-library[mcp]"
```

---

## Quick Start

```python
from CAL import Agent, GeminiLLM, StopTool, FullCompressionMemory

# Uses GEMINI_API_KEY env var when api_key is None
llm = GeminiLLM(model="gemini-3-flash-preview", api_key=None, max_tokens=4096)
summarizer_llm = GeminiLLM(model="gemini-3-flash-preview", api_key=None, max_tokens=2048)
memory = FullCompressionMemory(summarizer_llm=summarizer_llm, max_tokens=50000)

agent = Agent(
    llm=llm,
    system_prompt="You are a helpful assistant.",
    max_calls=10,
    max_tokens=4096,
    memory=memory,
    agent_name="my-agent",
    tools=[StopTool()]
)

result = agent.run("Hello, how can you help me?")
print(result.content)
```

---

## Architecture

```
User Query → Agent
               ├── LLM (GeminiLLM / AnthropicVertexLLM)
               ├── Memory (FullCompressionMemory)
               ├── Tools (@tool, @subagent, MCP)
               └── Logger (MaximLogger / LangSmithLogger)
```

---

## Core Components

| Component | Description |
|-----------|-------------|
| [[Agent]] | Agentic loop with tool execution, retry logic, progress events |
| [[LLM Providers]] | GeminiLLM and AnthropicVertexLLM |
| [[Tools]] | `@tool` decorator, StopTool, return format |
| [[SubAgents]] | `@subagent` decorator for multi-agent delegation |
| [[MCP Integration]] | Connect to any MCP server |
| [[Memory and Compression]] | FullCompressionMemory with LLM-based summarization |
| [[Messages and Content Blocks]] | Message types and content blocks |
| [[Error Handling and Retries]] | Exponential backoff and retry logic |
| [[Logging]] | MaximLogger and LangSmithLogger |
