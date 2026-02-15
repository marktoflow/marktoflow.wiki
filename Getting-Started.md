# Getting Started

Get up and running with marktoflow in under 5 minutes.

---

## Quick Start

```bash
# 1. Install
npm install -g marktoflow

# 2. Initialize a project
marktoflow init

# 3. Run a workflow
marktoflow run workflow.md
```

## Your First Workflow

Create a file called `hello.md`:

```yaml
---
workflow:
  id: hello-world
  name: Hello World

steps:
  - action: core.log
    inputs:
      message: "Hello from marktoflow!"
---

# Hello World

A simple test workflow.
```

Run it:

```bash
marktoflow run hello.md
```

## A Real Workflow: Slack Notification

```yaml
---
workflow:
  id: notify-slack
  name: Slack Notification

tools:
  slack:
    sdk: '@slack/web-api'
    auth:
      token: '${SLACK_BOT_TOKEN}'

inputs:
  message:
    type: string
    required: true
    default: "Hello from marktoflow!"

steps:
  - action: slack.chat.postMessage
    inputs:
      channel: '#general'
      text: '{{ inputs.message }}'
    output_variable: result
---
```

```bash
export SLACK_BOT_TOKEN="xoxb-your-token"
marktoflow run notify.md --input message="Deployment complete!"
```

## Using AI Agents

Already have a GitHub Copilot, Claude, or Codex subscription? Use it directly:

```bash
marktoflow run workflow.md --agent copilot   # GitHub Copilot subscription
marktoflow run workflow.md --agent claude     # Claude CLI login
marktoflow run workflow.md --agent codex      # Codex CLI
marktoflow run workflow.md --agent ollama     # Free, runs locally
```

No extra API keys needed — marktoflow uses your existing CLI authentication.

## Dry Run Mode

Test workflows without making real API calls:

```bash
marktoflow run workflow.md --dry-run
```

## Visual Designer

Launch the drag-and-drop workflow editor:

```bash
marktoflow gui
```

Open `http://localhost:5173` in your browser.

## Next Steps

- [[Workflow Format]] — Learn the full workflow syntax
- [[CLI Commands]] — All available commands
- [[AI Agents]] — Configure AI agent providers
- [[Integrations Overview]] — Browse 38+ integrations
- [[Examples]] — Production-ready templates
