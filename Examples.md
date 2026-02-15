# Examples

Production-ready workflow templates in the `examples/` directory.

---

## AI Agent Workflows

### Agent Task Executor
Control AI agents (Claude, Copilot, OpenCode, Ollama) via Slack or Telegram. Send task instructions, get structured results with pass/fail status.

```bash
marktoflow run examples/agent-task-executor/workflow-slack.md
marktoflow run examples/agent-task-executor/workflow-telegram.md
```

Example: Send "Create a React component with email validation" → Agent executes → Returns "3/3 tasks passed"

### Parallel Agents
Run multiple AI agents concurrently:

- **multi-agent-code-review** — Security + Performance + Quality reviews in parallel (3x faster)
- **batch-pr-processing** — Review 50 PRs in 5 minutes instead of 25
- **consensus-decision** — Gather diverse AI perspectives

### Codebase Q&A
AI-powered Q&A about your codebase via Slack or Telegram.

### Copilot Code Review
PR review using GitHub Copilot subscription.

## Automation Workflows

### Daily Standup
Jira + Slack standup automation with scheduled triggers.

### Incident Response
Multi-service incident coordination across PagerDuty, Slack, and Jira.

### Approval Workflow
Human-in-the-loop with web forms for approval gates.

### Sprint Planning
AI-assisted sprint planning with Jira integration.

### Dependency Update
Automated dependency update PRs.

## Integration Examples

### Gmail Notification
Send emails via Gmail with OAuth.

### Google Docs Create
Create Google Docs programmatically.

### Google Drive
Upload/download files from Google Drive.

### Google Sheets Report
Generate reports in Google Sheets.

### Linear Sync
Sync issues with Linear.

### PostgreSQL Query
Run database queries.

### Web Automation
Browser automation with Playwright.

### OAuth Refresh Demo
Demonstrates automatic OAuth token refresh.

### Secrets Example
External secrets management (Vault, AWS, Azure).

### MCP Integration
Model Context Protocol server integration.

## Running Examples

```bash
# Run any example
marktoflow run examples/<example>/workflow.md

# Dry run (no API calls)
marktoflow run examples/<example>/workflow.md --dry-run

# With inputs
marktoflow run examples/<example>/workflow.md --input key=value

# With specific agent
marktoflow run examples/<example>/workflow.md --agent claude
```

## Creating Your Own

```bash
# Interactive template selection
marktoflow new

# Or start from scratch
marktoflow init
```

Each example includes a README.md with:
- Prerequisites and setup
- Environment variables needed
- Step-by-step instructions
- Expected output
