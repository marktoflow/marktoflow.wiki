# Architecture

How marktoflow works under the hood.

---

## System Overview

```
Workflow Layer (Markdown + YAML)
         ▼
Parser (TypeScript Core)
         ▼
Engine (Executor + State + Retry)
         ▼
Integrations / SDK Registry
    ├── Direct SDKs (@slack/web-api, @octokit/rest, etc.)
    ├── Native MCP (In-memory MCP Servers)
    ├── AI Agents (Claude, Copilot, OpenAI, Ollama)
    └── Script Tools (Local Executables)
```

## Package Structure

marktoflow is a monorepo with six published packages:

| Package | Description |
|---------|-------------|
| `marktoflow` | All-in-one install: `npm install -g marktoflow` |
| `@marktoflow/marktoflow` | Scoped metapackage (CLI + GUI + integrations) |
| `@marktoflow/core` | Parser, engine, state management, plugin system |
| `@marktoflow/cli` | Command-line interface and workflow runner |
| `@marktoflow/gui` | Visual workflow designer (web UI) |
| `@marktoflow/integrations` | 38 service integrations and AI adapters |

### Package Dependencies

```
@marktoflow/cli
├── @marktoflow/core
├── @marktoflow/integrations
└── @marktoflow/gui (optional)

@marktoflow/gui
└── @marktoflow/core

@marktoflow/integrations
└── @marktoflow/core
```

## Directory Structure

```
marktoflow/
├── packages/
│   ├── core/                 # Engine, State, Security, Costs, Plugins
│   │   └── src/
│   │       ├── parser.ts     # YAML + markdown parsing
│   │       ├── engine.ts     # Step execution with retry/circuit breaker
│   │       ├── state.ts      # SQLite persistence
│   │       ├── security.ts   # RBAC, audit logging
│   │       ├── costs.ts      # Cost tracking
│   │       └── plugins.ts    # Plugin system (17 hook types)
│   ├── cli/                  # CLI commands, OAuth flows
│   ├── gui/                  # Visual workflow designer
│   └── integrations/         # Service integrations + AI adapters
│       ├── services/         # 38 native integrations
│       └── adapters/         # AI agents (Copilot, Claude, OpenCode, Ollama)
├── examples/                 # Production-ready workflow templates
└── docs/                     # Documentation
```

## Core Components

### Parser

The parser reads markdown files with YAML frontmatter and produces a structured workflow definition:

1. Extracts YAML frontmatter (workflow metadata, tools, inputs, triggers)
2. Parses markdown body for step definitions in code blocks
3. Validates the workflow structure
4. Returns a typed `WorkflowDefinition` object

### Engine

The execution engine runs workflows step-by-step:

1. **SDK Initialization** — Creates SDK instances for configured tools
2. **Input Validation** — Validates inputs against schema
3. **Step Execution** — Runs each step with template resolution
4. **Error Handling** — Retry logic, circuit breaker, fallback
5. **State Management** — SQLite-based persistence
6. **Cost Tracking** — Tracks API usage costs

### SDK Registry

The registry manages tool integrations:

- **Direct SDKs** — Official npm packages (Slack, GitHub, Jira, etc.)
- **MCP Servers** — Model Context Protocol with in-memory communication
- **HTTP Client** — Universal REST API integration
- **Script Runner** — Execute bash, Python, Node.js scripts
- **AI Adapters** — Claude, Copilot, OpenAI, Ollama, Codex

### Template Engine

Nunjucks (Jinja2-compatible) processes all template expressions:

- Variable interpolation: `{{ variable }}`
- Filters: `{{ value | upper | trim }}`
- Control structures: `{% for %}`, `{% if %}`
- 60+ custom filters for strings, arrays, dates, regex, math

### Plugin System

17 hook types for extending marktoflow:

- Workflow lifecycle (before/after execution)
- Step lifecycle (before/after each step)
- Error handling hooks
- Authentication hooks
- Custom action registration

## Design Principles

1. **Markdown-native** — Workflows are readable `.md` files
2. **Direct SDK calls** — No wrapper APIs, use official packages
3. **Native MCP** — In-memory MCP server communication
4. **Self-hosted** — No telemetry, data stays local
5. **TypeScript-first** — Full type safety throughout

## Technology Stack

- **Runtime:** Node.js 18+
- **Language:** TypeScript (strict mode)
- **Package Manager:** pnpm (workspaces)
- **Build System:** Turborepo
- **Testing:** Vitest
- **Template Engine:** Nunjucks
- **State Store:** SQLite (better-sqlite3)
- **GUI:** React + Vite
