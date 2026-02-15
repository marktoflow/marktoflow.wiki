# Control Flow

Comprehensive control flow for building sophisticated workflows.

---

## Overview

marktoflow supports:
- **If/Else** — Conditional branching
- **Switch/Case** — Multi-way routing
- **For-Each** — Array iteration with loop metadata
- **While** — Conditional loops with safety limits
- **Parallel** — Concurrent execution with rate limiting
- **Map/Filter/Reduce** — Collection transformations
- **Try/Catch/Finally** — Error handling

All control flow features support unlimited nesting and work with template expressions.

---

## If/Else

```yaml
- type: if
  condition: "{{ count > 0 }}"
  then:
    - action: slack.chat.postMessage
      inputs:
        text: "Found {{ count }} items"
  else:
    - action: slack.chat.postMessage
      inputs:
        text: "No items found"
```

## Switch/Case

```yaml
- type: switch
  expression: "{{ incident.severity }}"
  cases:
    critical:
      - action: pagerduty.createIncident
    high:
      - action: jira.createIssue
        inputs:
          priority: "High"
  default:
    - action: slack.chat.postMessage
      inputs:
        text: "Low priority: {{ incident.title }}"
```

## For-Each Loops

```yaml
- type: for_each
  items: "{{ orders }}"
  item_variable: order
  steps:
    - action: process.order
      inputs:
        order_id: "{{ order.id }}"
        index: "{{ loop.index }}"
```

### Loop Variables

| Variable | Description |
|----------|-------------|
| `loop.index` | 0-based iteration index |
| `loop.first` | `true` on first iteration |
| `loop.last` | `true` on last iteration |
| `loop.length` | Total iterations |

## While Loops

```yaml
- type: while
  condition: "{{ retries < 3 }}"
  max_iterations: 10    # Safety limit (default: 100)
  steps:
    - action: api.call
      output_variable: result
```

## Parallel Execution

```yaml
- type: parallel
  max_concurrent: 3     # Rate limiting
  on_error: continue    # 'stop' (default) or 'continue'
  branches:
    - id: fetch_jira
      steps:
        - action: jira.issueSearch
          output_variable: jira_data
    - id: fetch_github
      steps:
        - action: github.issues.list
          output_variable: github_data
```

Each branch gets a cloned context. Output variables are merged after completion.

## Map/Filter/Reduce

### Map — Transform each item
```yaml
- type: map
  items: "{{ orders }}"
  item_variable: order
  expression: "{{ order.total }}"
  output_variable: totals
```

### Filter — Select matching items
```yaml
- type: filter
  items: "{{ orders }}"
  item_variable: order
  condition: "{{ order.total >= 1000 }}"
  output_variable: high_value
```

### Reduce — Aggregate to single value
```yaml
- type: reduce
  items: "{{ totals }}"
  item_variable: amount
  accumulator_variable: sum
  initial_value: 0
  expression: "{{ sum + amount }}"
  output_variable: total_revenue
```

## Try/Catch/Finally

```yaml
- type: try
  try:
    - action: primary_api.call
      output_variable: result
  catch:
    - action: fallback_api.call
      output_variable: result
    - action: slack.chat.postMessage
      inputs:
        text: "API failed: {{ error.message }}"
  finally:
    - action: metrics.record
      inputs:
        operation: completed
```

Error variables in catch: `error.message`, `error.stack`, `error.stepId`

## Nesting

Control flow can be nested to any depth:

```yaml
- type: parallel
  branches:
    - id: process_orders
      steps:
        - type: for_each
          items: "{{ orders }}"
          steps:
            - type: if
              condition: "{{ order.total >= 1000 }}"
              then:
                - action: process.highValue
```

## Best Practices

1. **Use meaningful variable names** — `customer` not `x`
2. **Keep conditions simple** — Extract complex logic into prior steps
3. **Set while loop limits** — Always use `max_iterations`
4. **Limit parallel concurrency** — Respect API rate limits
5. **Use map/filter/reduce** over for-each for data transformations
6. **Avoid deep nesting** — Use sub-workflows for complex logic
7. **Handle errors early** — Wrap risky operations in try/catch
