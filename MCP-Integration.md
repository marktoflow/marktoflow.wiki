# MCP Integration

Native Model Context Protocol support with in-memory communication.

---

## Overview

marktoflow v2.0 includes **native MCP support**:
- Direct npm package imports (no subprocess bridging)
- In-memory communication (fast and efficient)
- Automatic tool discovery from MCP servers
- Type-safe operations with Zod validation
- Works with any MCP-compatible server

## Configuration

```yaml
tools:
  <tool_name>:
    sdk: <mcp-package-name>
    auth:
      token: ${TOKEN_ENV_VAR}
    options:
      <server-specific-options>
```

## Examples

### Filesystem Server
```yaml
tools:
  filesystem:
    sdk: '@modelcontextprotocol/server-filesystem'
    options:
      allowedDirectories: ['./data', './uploads']
      maxFileSize: 10485760

# Usage: filesystem.read_file, filesystem.write_file, filesystem.list_directory
```

### Slack MCP Server
```yaml
tools:
  slack:
    sdk: '@modelcontextprotocol/server-slack'
    auth:
      token: ${SLACK_BOT_TOKEN}

# Usage: slack.chat_postMessage, slack.users_list
```

### GitHub MCP Server
```yaml
tools:
  github:
    sdk: '@modelcontextprotocol/server-github'
    auth:
      token: ${GITHUB_TOKEN}
    options:
      owner: 'myorg'
      repo: 'myrepo'

# Usage: github.create_issue, github.list_pull_requests
```

### Custom MCP Server
```yaml
tools:
  custom:
    sdk: './my-custom-mcp-server.js'
    options:
      customOption: 'value'
```

## How It Works

1. **Install package**: `npm install @modelcontextprotocol/server-slack`
2. **Configure in workflow**: Add to `tools` with `sdk` pointing to package
3. **Use in steps**: `toolName.operation` (e.g., `slack.chat_postMessage`)
4. **Auto-discovery**: marktoflow discovers all operations from the MCP server

## MCP vs SDK Integration

| Feature | MCP Servers | SDK Packages |
|---------|-------------|--------------|
| Protocol | Model Context Protocol | Direct SDK calls |
| Setup | `npm install` package | `npm install` + adapter |
| Discovery | Automatic tool listing | Manual definitions |
| Type Safety | Built-in with Zod | SDK-dependent |
| Best For | Standardized tools | Custom integrations |
