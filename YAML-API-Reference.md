# YAML API Reference

Complete API reference for marktoflow workflow YAML syntax.

---

## Table of Contents

1. [Workflow Structure](#workflow-structure)
2. [Tool Configuration](#tool-configuration)
3. [Inputs & Outputs](#inputs--outputs)
4. [Triggers](#triggers)
5. [Steps](#steps)
6. [Built-in Actions](#built-in-actions)
7. [Error Handling](#error-handling)
8. [Permissions](#permissions)
9. [External Prompts](#external-prompts)

---

## Workflow Structure

```yaml
---
workflow:
  id: string              # Required
  name: string            # Required
  version: string         # Optional (default: "1.0.0")
  description: string     # Optional
  author: string          # Optional
  tags: string[]          # Optional

tools: { }               # Tool configurations
inputs: { }              # Input parameters
outputs: { }             # Output definitions
triggers: [ ]            # Trigger configurations
steps: [ ]               # Step definitions (or in markdown body)
permissions: { }         # Workflow-level permissions
secrets: { }             # External secrets config
---
```

## Tool Configuration

```yaml
tools:
  <name>:
    sdk: string           # npm package, MCP server, or built-in
    auth: { }             # Credentials (${ENV_VAR} or ${secret:provider://path})
    options: { }          # Tool-specific options
```

## Inputs & Outputs

```yaml
inputs:
  <name>:
    type: string | number | boolean | array | object
    required: boolean
    default: any
    description: string
    enum: any[]
    pattern: string       # Regex for strings
    min: number
    max: number

outputs:
  <name>:
    type: string | number | boolean | array | object
    description: string
```

## Triggers

```yaml
triggers:
  - type: schedule
    config:
      cron: "0 9 * * 1-5"
      timezone: America/New_York

  - type: webhook
    config:
      path: /hooks/deploy
      method: POST
      secret: ${WEBHOOK_SECRET}

  - type: file_watch
    config:
      path: ./data
      pattern: "*.json"
      events: [create, update]

  - type: manual
```

## Steps

### Action Step
```yaml
- id: string
  action: <tool>.<method>
  inputs: { }
  output_variable: string
  timeout: number           # ms (default: 60000)
  model: string             # Override AI model
  agent: string             # Override agent backend
  prompt: string            # External prompt file
  prompt_inputs: { }        # Prompt variables
  conditions: string[]      # Execution conditions
  error_handling:
    action: stop | continue | rollback
    max_retries: number
    retry_delay_seconds: number
    fallback_action: string
```

### Sub-Workflow Step
```yaml
- workflow: ./path/to/workflow.md
  inputs: { }
  output_variable: string
  use_subagent: boolean
  subagent_config:
    model: string
    max_turns: number
```

### Control Flow Steps

See [[Control Flow]] for full documentation.

```yaml
# If/Else
- type: if
  condition: "{{ expr }}"
  then: [ ]
  else: [ ]

# Switch/Case
- type: switch
  expression: "{{ expr }}"
  cases:
    value1: [ ]
    value2: [ ]
  default: [ ]

# For-Each
- type: for_each
  items: "{{ array }}"
  item_variable: item
  steps: [ ]

# While
- type: while
  condition: "{{ expr }}"
  max_iterations: 100
  steps: [ ]

# Parallel
- type: parallel
  max_concurrent: number
  on_error: stop | continue
  branches:
    - id: string
      steps: [ ]

# Map / Filter / Reduce
- type: map
  items: "{{ array }}"
  expression: "{{ item.field }}"
  output_variable: result

- type: filter
  items: "{{ array }}"
  condition: "{{ item.active }}"
  output_variable: result

- type: reduce
  items: "{{ array }}"
  accumulator_variable: sum
  initial_value: 0
  expression: "{{ sum + item }}"
  output_variable: result

# Try/Catch
- type: try
  try: [ ]
  catch: [ ]
  finally: [ ]
```

## Built-in Actions

### Workflow Control
| Action | Description |
|--------|-------------|
| `workflow.set_outputs` | Set workflow output values |
| `workflow.log` | Log with severity levels |
| `workflow.sleep` | Pause execution (ms) |
| `workflow.fail` | Fail with error message |
| `workflow.timestamp` | Generate timestamp |
| `workflow.noop` | No-operation placeholder |

### Core Tools
| Action | Description |
|--------|-------------|
| `core.log` | Log messages (alias: workflow.log) |
| `core.set` | Set multiple variables |
| `core.transform` | Array operations (map, filter, reduce, find, group_by, unique, sort) |
| `core.extract` | Safe nested property access |
| `core.format` | Format values (date, number, currency, string, json) |
| `core.writeFile` | Write files to filesystem |

### File Operations
| Action | Description |
|--------|-------------|
| `file.read` | Read files (text, docx, pdf, xlsx, binary) |
| `file.write` | Write files (text, json, binary) |

### Script Execution
| Action | Description |
|--------|-------------|
| `script.execute` | Run bash, Python, Node.js scripts |
| `script` | Inline JavaScript with workflow context |

### Parallel AI
| Action | Description |
|--------|-------------|
| `parallel.spawn` | Run multiple AI agents concurrently |
| `parallel.map` | Process arrays in parallel |

### HTTP
| Action | Description |
|--------|-------------|
| `http.request` | Generic HTTP request |
| `<tool>.get/post/put/patch/delete` | HTTP methods |
| `<tool>.query` | GraphQL queries |

## Error Handling

### Step-Level
```yaml
error_handling:
  action: stop | continue | rollback
  max_retries: 3
  retry_delay_seconds: 5
  fallback_action: <tool>.<method>
```

### Circuit Breaker
Automatic per-service: 5 failures → open circuit, 30s recovery timeout.

### Failover
```yaml
failover_config:
  fallback_agents: [copilot, claude-agent, opencode]
  max_failover_attempts: 2
```

## Permissions

```yaml
permissions:
  read: true | string[]
  write: true | string[]
  execute: true | string[]
  allowed_commands: string[]
  blocked_commands: string[]
  allowed_directories: string[]
  blocked_paths: string[]
  network: boolean
  allowed_hosts: string[]
  max_file_size: number
```

## External Prompts

Store prompts in separate `.md` files:

```yaml
- action: agent.chat.completions
  prompt: ./prompts/code-review.md
  prompt_inputs:
    code: '{{ inputs.code }}'
    language: typescript
```

Prompt files support YAML frontmatter for variable definitions and Nunjucks templates.

## Variable Resolution

- **Inputs:** `{{ inputs.name }}`
- **Step outputs:** `{{ output_variable_name }}`
- **Nested:** `{{ user.profile.email }}`
- **Arrays:** `{{ items[0] }}`
- **Env vars in auth:** `${ENV_VAR}`
- **Secrets:** `${secret:vault://path}`
- **Loop vars:** `{{ loop.index }}`, `{{ loop.first }}`, `{{ loop.last }}`
- **Error vars:** `{{ error.message }}`, `{{ error.stepId }}`

See [[Template Expressions]] for the full template reference.
