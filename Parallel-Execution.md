# Parallel Execution

Run multiple AI agents concurrently for faster processing and diverse perspectives.

---

## Use Cases

- Code review from multiple perspectives (security, performance, quality)
- Batch processing (PRs, issues, documents)
- Gathering consensus from different models
- A/B testing models on the same task

## parallel.spawn

Execute multiple AI agents concurrently:

```yaml
- action: parallel.spawn
  inputs:
    agents:
      - id: security
        provider: claude
        model: sonnet
        prompt: "Security review: {{ code }}"
      - id: performance
        provider: copilot
        prompt: "Performance review: {{ code }}"
      - id: quality
        provider: claude
        model: haiku
        prompt: "Code quality review: {{ code }}"
    wait: all
    timeout: 90s
    onError: partial
  output_variable: reviews
```

### Wait Strategies

| Strategy | Description |
|----------|-------------|
| `all` (default) | Wait for all agents |
| `any` | Return when fastest completes |
| `majority` | Wait for >50% |
| `<number>` | Wait for specific count |

### Error Handling

| Strategy | Description |
|----------|-------------|
| `fail` (default) | Fail if any agent fails |
| `continue` | Continue with successful results |
| `partial` | Fail only if all agents fail |

## parallel.map

Process arrays in parallel:

```yaml
- action: parallel.map
  inputs:
    items: '{{ pull_requests }}'
    concurrency: 5
    agent:
      provider: claude
      model: haiku
      prompt: |
        Review PR #{{ item.number }}: {{ item.title }}
        Files: {{ item.changed_files }}
    timeout: 60s
    onError: continue
  output_variable: reviews
```

Context variables: `{{ item }}`, `{{ itemIndex }}`

## Performance

| Scenario | Sequential | Parallel | Speedup |
|----------|-----------|----------|---------|
| 3 code reviews (30s each) | 90s | 30s | 3x |
| 50 PRs @ concurrency=5 | 25min | 5min | 5x |
| 50 PRs @ concurrency=10 | 25min | 2.5min | 10x |

## Best Practices

1. **Set appropriate concurrency** to avoid rate limits:
   - Conservative: `concurrency: 5`
   - Moderate: `concurrency: 10`
   - Aggressive: `concurrency: 20`

2. **Use cheaper models for batch operations**:
   - Simple tasks: `haiku`, `gpt-3.5`
   - Standard: `sonnet`, `gpt-4`
   - Complex: `opus`, `gpt-4-turbo`

3. **Handle partial results**: `onError: continue`

4. **Monitor costs**: `{{ results.costs.total }}`

5. **Test with small batches**: `{{ items | slice(0, 5) }}`

## Control Flow Parallel

For non-AI parallel execution:

```yaml
- type: parallel
  max_concurrent: 3
  on_error: continue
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

## Examples

See the `examples/parallel-agents/` directory:
- **multi-agent-code-review** — Security + Performance + Quality in parallel
- **batch-pr-processing** — Review 50 PRs in 5 minutes
- **consensus-decision** — Diverse AI perspectives for better decisions
