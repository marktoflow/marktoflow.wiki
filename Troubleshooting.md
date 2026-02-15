# Troubleshooting

Common issues and solutions.

---

## Debug Mode

```bash
marktoflow run workflow.md --debug
```

Provides: workflow details, parsed inputs, step execution, error details, execution context.

## Common Issues

### 1. "Cannot read properties of undefined"

SDK method call failed.

**Fix:**
1. Enable debug mode: `marktoflow run workflow.md --debug`
2. Check action name is correct: `slack.chat.postMessage` (not `slack.postMessage`)
3. Verify credentials: `echo $SLACK_BOT_TOKEN`

### 2. "401 Unauthorized" or "403 Forbidden"

Authentication failed.

**Fix:**
1. Run `marktoflow doctor` to check environment
2. Verify tokens are correct and not expired
3. Regenerate: `marktoflow connect <service>`

### 3. "404 Not Found"

Resource doesn't exist.

**Fix:**
1. Use `--debug` to see the request
2. Verify IDs and parameters
3. Check API endpoint (Cloud vs Server)

### 4. "Unknown agent provider"

Invalid `--agent` flag.

**Supported:** `claude`, `openai`, `copilot`, `ollama`, `codex`, `vllm`, `opencode`

### 5. "Workflow not found"

**Fix:**
```bash
ls -la workflow.md                         # Check file exists
marktoflow workflow list                    # List available
marktoflow run examples/path/workflow.md   # Use full path
```

### 6. Template Syntax Errors

```yaml
# Correct
text: "{{ inputs.message }}"

# Wrong - missing quotes
text: {{ inputs.message }}

# Wrong - single braces
text: "{ inputs.message }"
```

Validate: `marktoflow run workflow.md --dry-run`

### 7. Step Always Skipped

- Use `--debug` to see conditions
- Check condition syntax: `{{ result.success == true }}`
- Verify `output_variable` names match between steps

### 8. Timeout Errors

```yaml
action: long-running-task
timeout: 300000    # 5 minutes in ms
```

### 9. Environment Variable Not Found

```bash
marktoflow doctor            # Check environment
echo $VARIABLE_NAME          # Verify it's set
echo "VAR=value" >> .env     # Add to .env file
```

### 10. SDK Initialization Failed

- Check `sdk` name matches npm package
- Run `marktoflow tools list`
- Verify auth config (e.g., Jira needs `host`, `email`, `api_token`)

## Diagnostic Tools

```bash
marktoflow run workflow.md --debug     # Full debug output
marktoflow run workflow.md --verbose   # Step-by-step
marktoflow run workflow.md --dry-run   # Test without API calls
marktoflow debug workflow.md            # Interactive debugger
marktoflow doctor                       # Environment check
marktoflow workflow validate file.md    # Syntax validation
```

### Interactive Debugger Commands

| Command | Description |
|---------|-------------|
| `continue` | Run to next breakpoint |
| `step` | Execute next step |
| `variables` | Show current variables |
| `inspect <var>` | Inspect variable value |
| `quit` | Exit debugger |

## Reporting Issues

Include in bug reports:

```bash
marktoflow run workflow.md --debug > debug.log 2>&1
marktoflow doctor
marktoflow version
node --version
```

Report at: https://github.com/marktoflow/marktoflow/issues
