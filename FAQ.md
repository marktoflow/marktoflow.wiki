# FAQ

Frequently asked questions about marktoflow.

---

## General

### What is marktoflow?
An open-source AI workflow automation framework where workflows are plain markdown files. It connects 38+ services with AI agents and runs entirely on your infrastructure.

### How is marktoflow different from Zapier/n8n?
marktoflow workflows are Git-native markdown files (not proprietary JSON), include built-in AI agent support with tool calling, support local LLMs, and are fully self-hosted with no telemetry.

### Is marktoflow free?
Yes. Licensed under AGPL-3.0 — free for personal and open source use. Commercial licensing is available for organizations that can't comply with AGPL terms.

### Does marktoflow send data to external servers?
No. marktoflow has zero telemetry. Data only leaves your infrastructure when you explicitly call external APIs in your workflows.

## AI Agents

### Do I need API keys for AI?
Not necessarily. If you have GitHub Copilot, Claude CLI, or Codex subscriptions, marktoflow uses your existing authentication:

```bash
marktoflow run workflow.md --agent copilot   # Uses Copilot subscription
marktoflow run workflow.md --agent claude     # Uses Claude CLI login
marktoflow run workflow.md --agent ollama     # Free, local
```

### Can I use local/offline LLMs?
Yes. marktoflow supports llama.cpp, VLLM, Ollama, and any OpenAI-compatible endpoint:

```yaml
tools:
  ai:
    sdk: openai
    auth:
      base_url: http://localhost:8000/v1
      api_key: dummy
    options:
      model: auto
```

### What's tool calling?
Tool calling (function calling) lets AI models decide which tools to call, execute them, and reason over results in an agentic loop. Supported with OpenAI, local servers, and Claude.

## Workflows

### Where are workflows stored?
Workflows are markdown files in your project directory. They're version-controlled with Git like any other code.

### Can workflows call other workflows?
Yes, using sub-workflows:
```yaml
- workflow: ./common/validate-input.md
  inputs:
    data: '{{ inputs.email }}'
```

### How do I pass inputs to a workflow?
```bash
marktoflow run workflow.md --input channel="#general" --input message="Hello"
```

### How do I test without making API calls?
```bash
marktoflow run workflow.md --dry-run
```

## Integrations

### Which services are supported?
38 native integrations: Slack, GitHub, GitLab, Jira, Gmail, Outlook, Linear, Notion, Discord, Google Suite, Telegram, WhatsApp, databases (Supabase, PostgreSQL, MySQL), storage (S3, Dropbox), and more. Plus any REST API via the HTTP client.

### How do I connect to an unsupported service?
Use the HTTP integration to connect to any REST or GraphQL API:
```yaml
tools:
  api:
    sdk: 'http'
    options:
      base_url: 'https://api.example.com'
    auth:
      type: 'bearer'
      token: '${API_TOKEN}'
```

### What is MCP?
Model Context Protocol — a standard for AI tool integration. marktoflow supports MCP servers natively with in-memory communication.

## Setup

### What Node.js version do I need?
Node.js 18 or higher.

### How do I handle credentials securely?
- Store in `~/.marktoflow/.env` (global, not tracked by git)
- Use `.gitignore` for all `.env` files
- For production: use external secrets (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault)

### How do I set up OAuth for Gmail?
```bash
# 1. Add credentials to ~/.marktoflow/.env
# 2. Run OAuth flow
marktoflow connect gmail
# 3. Use in workflows
```

## Visual Designer

### How do I launch the GUI?
```bash
marktoflow gui
```
Opens at `http://localhost:5173`.

### Does the GUI require a separate install?
No, it's included in the standard installation.

## Getting Help

- [GitHub Issues](https://github.com/marktoflow/marktoflow/issues) — Bug reports
- [GitHub Discussions](https://github.com/marktoflow/marktoflow/discussions) — Questions, ideas
- [Contributing](https://github.com/marktoflow/marktoflow/blob/main/CONTRIBUTING.md) — PRs welcome
