# AI Agents

Configure and use AI agent providers with marktoflow.

---

## Available Agents

| Agent | CLI Flag | Description |
|-------|----------|-------------|
| Claude Agent | `--agent claude` | Anthropic Claude via Agent SDK |
| OpenAI | `--agent openai` | OpenAI GPT models (also VLLM, local endpoints) |
| GitHub Copilot | `--agent copilot` | GitHub Copilot SDK |
| Ollama | `--agent ollama` | Local LLM via Ollama |
| Codex | `--agent codex` | OpenAI Codex SDK |
| VLLM | `--agent vllm` | Local VLLM inference |
| OpenCode | `--agent opencode` | OpenCode AI agent |

## Claude Agent

### Setup
```bash
# Option 1: API key
export ANTHROPIC_API_KEY="your-api-key"

# Option 2: Claude CLI OAuth (no API key needed)
claude login
```

### Usage
```bash
marktoflow run workflow.md --agent claude
marktoflow run workflow.md --agent claude --model claude-sonnet-4-20250514
```

### Workflow Config
```yaml
tools:
  claude:
    sdk: claude-agent
    auth:
      api_key: '${ANTHROPIC_API_KEY}'
    options:
      model: claude-sonnet-4-20250514
      permissionMode: acceptEdits
      maxTurns: 50
```

## OpenAI

### Setup
```bash
export OPENAI_API_KEY="your-api-key"
```

### Usage
```bash
marktoflow run workflow.md --agent openai
marktoflow run workflow.md --agent openai --model gpt-4o
```

### Workflow Config
```yaml
tools:
  ai:
    sdk: openai
    auth:
      api_key: '${OPENAI_API_KEY}'
    options:
      model: gpt-4o
```

### Available Methods

| Method | Description |
|--------|-------------|
| `ai.generate` | Simple text generation |
| `ai.chatCompletion` | Full chat completion |
| `ai.chatWithTools` | Agentic tool-calling loop |
| `ai.generateJSON` | JSON mode |
| `ai.generateStructured` | JSON Schema validation |
| `ai.chatStream` | Streaming chat |
| `ai.embeddings` | Text embeddings |

## Local LLMs (llama.cpp, VLLM, LM Studio)

Any OpenAI-compatible server works:

### Setup
```bash
# llama.cpp with tool calling
llama-server -m model.gguf --port 8000 --jinja

# VLLM
vllm serve model-name --port 8000

# Ollama
ollama serve
```

### Workflow Config
```yaml
tools:
  ai:
    sdk: openai
    auth:
      base_url: http://localhost:8000/v1
      api_key: dummy    # Required by SDK, not validated
    options:
      model: auto       # Auto-detect from server
```

When `model: auto` is set with a custom `base_url`, marktoflow queries `/v1/models` and auto-selects the first model.

## Tool Calling (Agentic Workflows)

The OpenAI adapter supports full function calling:

```yaml
- id: research
  action: ai.chatWithTools
  inputs:
    messages:
      - role: system
        content: "Use tools to answer questions."
      - role: user
        content: "{{ inputs.query }}"
    tools:
      - type: function
        function:
          name: search
          description: Search for information
          parameters:
            type: object
            properties:
              query: { type: string }
            required: [query]
    tool_choice: auto
    maxTurns: 5
  output_variable: result
```

The agentic loop: send messages → model returns tool_calls → execute tools → append results → repeat until text response or maxTurns reached.

## Structured Output

### JSON Mode
```yaml
- action: ai.generateJSON
  inputs:
    messages:
      - role: user
        content: "Extract entities from: {{ inputs.text }}"
```

### Schema-Validated Output
```yaml
- action: ai.generateStructured
  inputs:
    messages:
      - role: user
        content: "Classify: {{ inputs.text }}"
    schema:
      name: classification
      schema:
        type: object
        properties:
          label: { type: string, enum: [spam, ham] }
          score: { type: number }
        required: [label, score]
```

## Ollama

```bash
ollama pull llama3.2
marktoflow run workflow.md --agent ollama --model llama3.2
```

## GitHub Copilot

```yaml
tools:
  copilot:
    sdk: '@github/copilot-sdk'
    options:
      model: gpt-4.1
      auto_start: true
```

Uses your existing Copilot subscription — no extra API keys.

## Per-Step Model Override

Mix models within a single workflow:

```yaml
# Fast model for quick tasks
- id: summary
  action: agent.chat.completions
  model: haiku
  inputs:
    messages:
      - role: user
        content: "Summarize: {{ text }}"

# Powerful model for complex tasks
- id: analysis
  action: agent.chat.completions
  model: opus
  agent: claude-agent
  inputs:
    messages:
      - role: user
        content: "Deep analysis: {{ code }}"
```

## Troubleshooting

### "Unknown agent provider"
Use supported names: `claude`, `openai`, `copilot`, `ollama`, `codex`, `vllm`, `opencode`

### "API key not set"
Set the appropriate variable: `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GITHUB_TOKEN`

### "Connection refused" (local endpoints)
Ensure your local server is running on the expected port.

### Tool calling not working
- Ensure `--jinja` flag for llama.cpp
- Check model supports tool calling
- Set `tool_choice: auto` or `required`
