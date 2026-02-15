# Security and Permissions

Enterprise security features: RBAC, audit logging, encrypted credentials, secrets management, and step-level permissions.

---

## Privacy & Data Residency

| Feature | marktoflow |
|---------|-----------|
| **Data residency** | Your infrastructure — nothing leaves unless you send it |
| **Local LLM support** | First-class — llama.cpp, VLLM, Ollama |
| **Air-gapped operation** | Full offline support with local models |
| **Audit trail** | Git history + SQLite execution logs |
| **Workflow transparency** | Plain markdown — read every step before it runs |
| **Telemetry** | None — zero phone-home, zero tracking |
| **Source available** | AGPL-3.0 — inspect, modify, self-host |

## Step-Level Permissions

Control what operations a workflow or individual steps can perform:

```yaml
permissions:
  read: boolean | string[]        # File reads
  write: boolean | string[]       # File writes
  execute: boolean | string[]     # Command execution
  allowed_commands: string[]      # Command whitelist
  blocked_commands: string[]      # Command blacklist
  allowed_directories: string[]   # Directory restrictions
  blocked_paths: string[]         # Blocked paths
  network: boolean                # Network access
  allowed_hosts: string[]         # Host whitelist
  max_file_size: number           # Max file size (bytes)
```

### Workflow-Level Permissions
```yaml
permissions:
  read: true
  write: ['./output/**', './tmp/**']
  blocked_commands: ['rm -rf', 'sudo', 'chmod']
  network: false
```

### Step-Level Overrides
```yaml
- id: analyze
  action: agent.chat.completions
  permissions:
    write: false
    execute: false
    network: false
```

Step permissions override workflow permissions. Lists are merged. Most restrictive limit wins.

## Credential Encryption

marktoflow encrypts stored credentials with AES-256-GCM:

- OAuth tokens saved to `.marktoflow/credentials/`
- Encrypted at rest
- Machine-specific encryption keys

## External Secrets Management

Reference external secret stores:

```yaml
tools:
  slack:
    sdk: '@slack/web-api'
    auth:
      token: '${secret:vault://slack/bot-token}'
  github:
    sdk: '@octokit/rest'
    auth:
      token: '${secret:aws://github-token}'
```

### Supported Providers

| Provider | Syntax |
|----------|--------|
| Environment | `${secret:env://VAR_NAME}` |
| HashiCorp Vault | `${secret:vault://path/to/secret}` |
| AWS Secrets Manager | `${secret:aws://secret-name#key}` |
| Azure Key Vault | `${secret:azure://secret-name}` |

### Configuration
```yaml
secrets:
  providers:
    - type: vault
      config:
        address: 'https://vault.example.com'
        token: '${VAULT_TOKEN}'
    - type: aws
      config:
        region: 'us-east-1'
  defaultCacheTTL: 300
```

Secrets are resolved at SDK initialization time.

## Automatic OAuth Token Refresh

marktoflow automatically refreshes expired OAuth2 tokens for:
- Gmail, Google Sheets, Calendar, Drive, Docs
- Outlook / Microsoft Graph API

How it works:
1. Check if access token is expired (or expires within 5 min)
2. Refresh using stored refresh token
3. Save new tokens to `.marktoflow/credentials/`
4. SDK initializes with valid token

## Security Best Practices

### 1. Use .gitignore
```bash
.env
.env.*
.marktoflow/.env
.marktoflow/credentials/
```

### 2. Global config for credentials
Store OAuth credentials in `~/.marktoflow/.env` (not tracked by git).

### 3. Use secret references
Reference secrets from Vault/AWS/Azure instead of env vars for production.

### 4. Restrict permissions
```yaml
permissions:
  write: ['./output/**']
  blocked_paths: ['.env', '**/secrets/**', '**/*.key']
  blocked_commands: ['rm -rf', 'sudo *']
```

### 5. Use read-only steps for AI analysis
```yaml
- id: review
  action: agent.chat.completions
  permissions:
    write: false
    execute: false
```
