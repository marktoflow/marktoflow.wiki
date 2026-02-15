# marktoflow Wiki

**Open-source AI workflow automation — your workflows are just markdown files.**

Use your Copilot/Claude/Codex subscriptions · 38 integrations · Tool calling · Local LLMs · Self-hosted

---

## Quick Navigation

### Getting Started
- [[Installation]] — Install via npm, npx, or from source
- [[Getting Started]] — Your first workflow in 3 commands
- [[Environment Setup]] — Configure API keys and credentials

### Core Concepts
- [[Architecture]] — How marktoflow works under the hood
- [[Workflow Format]] — Markdown + YAML workflow structure
- [[YAML API Reference]] — Complete API for workflow YAML syntax
- [[Template Expressions]] — Nunjucks-based templating with 60+ filters
- [[Control Flow]] — If/else, loops, parallel, map/filter/reduce, try/catch

### Integrations
- [[Integrations Overview]] — All 38 native SDK integrations
- [[AI Agents]] — Claude, Copilot, OpenAI, Ollama, Codex, local LLMs
- [[REST API Guide]] — Connect to any REST or GraphQL API
- [[MCP Integration]] — Model Context Protocol support

### Tools & UI
- [[CLI Commands]] — Complete CLI reference
- [[Visual Designer]] — Drag-and-drop GUI with AI assistance
- [[Triggers and Webhooks]] — Schedule, webhook, file watch, Slack Socket Mode

### Advanced
- [[Security and Permissions]] — RBAC, audit logging, secrets management
- [[Parallel Execution]] — Run multiple AI agents concurrently
- [[Examples]] — Production-ready workflow templates

### Help
- [[Troubleshooting]] — Common issues and solutions
- [[Contributing]] — Development setup and guidelines
- [[FAQ]] — Frequently asked questions

---

## What is marktoflow?

marktoflow is an agent automation framework where workflows are plain markdown files with YAML frontmatter. It provides:

- **38 native SDK integrations** — Slack, GitHub, Jira, Gmail, and more
- **AI agent support** — Use your existing Copilot, Claude, or Codex subscription
- **Local LLM support** — llama.cpp, VLLM, Ollama for air-gapped/offline use
- **Visual workflow designer** — Optional drag-and-drop GUI
- **Enterprise features** — RBAC, approvals, audit logging, cost tracking
- **Self-hosted** — No telemetry, your data never leaves your infrastructure

```bash
npm install -g marktoflow
marktoflow init
marktoflow run workflow.md
```

## License

[AGPL-3.0](https://github.com/marktoflow/marktoflow/blob/main/LICENSE) — Free for personal and open source use.
