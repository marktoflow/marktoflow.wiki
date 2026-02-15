# CLI Commands

Complete reference for all marktoflow CLI commands.

---

## Project Management

```bash
marktoflow init                    # Initialize project
marktoflow version                 # Show version
marktoflow doctor                  # Check environment
```

## Workflow Operations

```bash
marktoflow run <workflow.md>       # Run a workflow
marktoflow run --dry-run           # Simulate without executing
marktoflow run --debug             # Run with debug output
marktoflow run --verbose           # Verbose execution
marktoflow run --input key=value   # Pass inputs
marktoflow run --agent claude      # Use specific AI agent
marktoflow debug <workflow.md>     # Interactive step-by-step debugger
marktoflow workflow list           # List available workflows
marktoflow workflow validate <f>   # Validate workflow syntax
marktoflow new                     # Create workflow from template (interactive)
```

### Debug Commands

In interactive debug mode:
- `continue` — Run to next breakpoint
- `step` — Execute next step
- `variables` — Show current variables
- `inspect <variable>` — Inspect variable value
- `quit` — Exit debugger

## AI-Powered Updates

```bash
marktoflow update <workflow.md>                          # Interactive mode
marktoflow update <workflow.md> --prompt "Add error handling"  # With prompt
marktoflow update <workflow.md> --agent opencode         # Specify agent
marktoflow update --list-agents                          # List available agents
```

Supported coding agents: OpenCode, Claude Agent, OpenAI Codex, Cursor, Aider

## Visual Designer

```bash
marktoflow gui                     # Start visual workflow designer
marktoflow gui --port 3000         # Custom port (default: 5173)
marktoflow gui --open              # Open browser automatically
marktoflow gui --workflow ./path   # Open specific workflow
```

## Execution History

```bash
marktoflow history                        # List recent executions
marktoflow history --limit 20             # Limit results
marktoflow history --status failed        # Filter by status
marktoflow history <run-id>               # Detailed execution info
marktoflow history <run-id> --step <name> # Specific step details
marktoflow replay <run-id>                # Replay with same inputs
```

## Service Connections

```bash
marktoflow connect <service>       # Set up OAuth (gmail, outlook, etc.)
```

## Webhook Server

```bash
marktoflow serve                   # Start webhook server
marktoflow serve --port 3000       # Custom port
marktoflow serve -w workflow.md    # Serve specific workflow
marktoflow serve --socket          # Use Slack Socket Mode
marktoflow serve -d /path          # Workflow directory
marktoflow serve --agent claude    # Default agent for workflows
```

## Distributed Execution

```bash
marktoflow worker                  # Start a workflow worker
marktoflow trigger                 # Start trigger service (Scheduler)
```

## Developer Tools

```bash
marktoflow agent list              # List available AI agents
marktoflow tools list              # List registered tools
marktoflow bundle list             # List workflow bundles
```

## Common Flags

| Flag | Description |
|------|-------------|
| `--debug` | Enable debug output |
| `--verbose` | Verbose execution |
| `--dry-run` | Simulate without executing |
| `--input key=value` | Pass workflow inputs |
| `--agent <name>` | Use specific AI agent |
| `--model <name>` | Override AI model |
| `--help` | Show help |
