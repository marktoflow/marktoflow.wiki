# Workflow Format

marktoflow workflows are markdown files with YAML frontmatter.

---

## Basic Structure

```yaml
---
workflow:
  id: my-workflow
  name: My Workflow
  version: 1.0.0
  description: What this workflow does

tools:
  slack:
    sdk: '@slack/web-api'
    auth:
      token: '${SLACK_BOT_TOKEN}'

inputs:
  message:
    type: string
    required: true

triggers:
  - type: manual

steps:
  - id: step1
    action: slack.chat.postMessage
    inputs:
      channel: '#general'
      text: '{{ inputs.message }}'
    output_variable: result
---

# My Workflow

Documentation about this workflow goes here.
```

## Workflow Metadata

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `id` | string | Yes | Unique workflow identifier |
| `name` | string | Yes | Human-readable name |
| `version` | string | No | Semantic version (default: "1.0.0") |
| `description` | string | No | Workflow description |
| `author` | string | No | Author name or email |
| `tags` | string[] | No | Tags for categorization |

## Tool Configuration

Define external services used by the workflow:

```yaml
tools:
  <tool_name>:
    sdk: string          # npm package or built-in SDK name
    auth:                # Authentication credentials
      <key>: string      # Plain values, ${ENV_VAR}, or ${secret:provider://path}
    options:             # Tool-specific options
      <key>: any
```

### Authentication Types

**API Token** (Slack, GitHub, Notion, Discord):
```yaml
auth:
  token: ${SLACK_BOT_TOKEN}
```

**OAuth2** (Gmail, Google services, Outlook):
```yaml
auth:
  client_id: ${GOOGLE_CLIENT_ID}
  client_secret: ${GOOGLE_CLIENT_SECRET}
  refresh_token: ${GOOGLE_REFRESH_TOKEN}
```

**API Key** (Linear, Airtable):
```yaml
auth:
  api_key: ${LINEAR_API_KEY}
```

**Email + Token** (Jira, Confluence):
```yaml
auth:
  host: https://company.atlassian.net
  email: user@company.com
  api_token: ${JIRA_API_TOKEN}
```

**Database** (PostgreSQL, MySQL):
```yaml
auth:
  host: localhost
  port: 5432
  database: mydb
  user: postgres
  password: ${DB_PASSWORD}
```

## Inputs

Define workflow parameters with validation:

```yaml
inputs:
  channel:
    type: string
    required: true
    pattern: "^#[a-z0-9-]+$"
  priority:
    type: string
    default: medium
    enum: [low, medium, high, critical]
  max_retries:
    type: number
    default: 3
    min: 0
    max: 10
```

| Property | Type | Description |
|----------|------|-------------|
| `type` | string | `string`, `number`, `boolean`, `array`, `object` |
| `required` | boolean | Whether input is required |
| `default` | any | Default value |
| `description` | string | Human-readable description |
| `enum` | any[] | Allowed values |
| `pattern` | string | Regex pattern for strings |
| `min`/`max` | number | Min/max value or length |

Access inputs in steps: `{{ inputs.channel }}`

## Outputs

Define what the workflow returns:

```yaml
outputs:
  summary:
    type: string
    description: Generated summary
  count:
    type: number
    description: Items processed
```

Set outputs explicitly:
```yaml
action: workflow.set_outputs
inputs:
  summary: '{{ generated_summary }}'
  count: '{{ items.length }}'
```

## Steps

Steps can be defined in YAML frontmatter or in markdown code blocks:

### In Frontmatter

```yaml
steps:
  - id: step1
    action: slack.chat.postMessage
    inputs:
      channel: '#general'
      text: 'Hello!'
    output_variable: result
```

### In Markdown Body

```markdown
## Step 1: Send Message

\`\`\`yaml
action: slack.chat.postMessage
inputs:
  channel: '#general'
  text: 'Hello!'
output_variable: result
\`\`\`
```

### Step Properties

| Property | Type | Description |
|----------|------|-------------|
| `id` | string | Step identifier (auto-generated if omitted) |
| `name` | string | Human-readable name |
| `action` | string | Tool action (e.g., `slack.chat.postMessage`) |
| `inputs` | object | Action inputs |
| `output_variable` | string | Variable to store output |
| `conditions` | string[] | Conditions for execution |
| `timeout` | number | Timeout in milliseconds |
| `model` | string | Override AI model for this step |
| `agent` | string | Override agent backend |
| `error_handling` | object | Retry and fallback config |

## Sub-Workflows

Call other workflows as steps:

```yaml
- id: validate
  workflow: ./common/validate-input.md
  inputs:
    data: '{{ inputs.email }}'
  output_variable: validation_result
```

## Environment Variables

Reference env vars in tool auth and input defaults using `${VAR}` syntax:

```yaml
auth:
  token: ${SLACK_BOT_TOKEN}
```

Template variables use `{{ var }}` syntax (double braces).

## Next Steps

- [[YAML API Reference]] — Complete API reference
- [[Template Expressions]] — Nunjucks template system
- [[Control Flow]] — Conditionals, loops, parallel execution
