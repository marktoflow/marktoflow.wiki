# Environment Setup

Configure API keys, credentials, and environment variables.

---

## How It Works

marktoflow **automatically loads** `.env` files at startup. No manual sourcing required.

### Load Order (later overrides earlier)

1. `~/.marktoflow/.env` — Global user config (recommended for credentials)
2. Project root `.env` — Project-specific config
3. `.marktoflow/.env` — Project marktoflow directory
4. `process.env` — Existing environment variables (highest priority)

## Quick Setup

```bash
# Create global config (recommended)
mkdir -p ~/.marktoflow
nano ~/.marktoflow/.env
```

Add your credentials:

```bash
# AI Providers
ANTHROPIC_API_KEY=sk-ant-xxx
OPENAI_API_KEY=sk-xxx

# Slack
SLACK_BOT_TOKEN=xoxb-xxx
SLACK_APP_TOKEN=xapp-xxx

# GitHub
GITHUB_TOKEN=ghp_xxx

# Jira
JIRA_BASE_URL=https://your-domain.atlassian.net
JIRA_EMAIL=your-email@example.com
JIRA_API_TOKEN=your-api-token

# Google OAuth
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-client-secret
GOOGLE_REDIRECT_URI=http://localhost:8484/callback
```

## OAuth Setup

For Gmail, Outlook, and Google services:

```bash
# Set up credentials first in .env, then:
marktoflow connect gmail
marktoflow connect outlook
```

marktoflow will:
1. Read credentials from your `.env`
2. Open browser for OAuth
3. Save tokens to `.marktoflow/credentials/`
4. Exit automatically

## Common Environment Variables

### AI Providers
| Variable | Service |
|----------|---------|
| `ANTHROPIC_API_KEY` | Claude API |
| `OPENAI_API_KEY` | OpenAI API |
| `GOOGLE_API_KEY` | Google Gemini |

### Services
| Variable | Service |
|----------|---------|
| `GITHUB_TOKEN` | GitHub API |
| `SLACK_BOT_TOKEN` | Slack Bot |
| `SLACK_APP_TOKEN` | Slack Socket Mode |
| `JIRA_API_TOKEN` | Jira API |
| `LINEAR_API_KEY` | Linear API |
| `NOTION_API_KEY` | Notion API |

### Google Services
| Variable | Description |
|----------|-------------|
| `GOOGLE_CLIENT_ID` | OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | OAuth client secret |
| `GOOGLE_REDIRECT_URI` | OAuth redirect URI |
| `GOOGLE_REFRESH_TOKEN` | OAuth refresh token |

## Security Best Practices

### 1. Use .gitignore
```bash
.env
.env.*
!.env.example
.marktoflow/.env
.marktoflow/credentials/
```

### 2. Global config for sensitive credentials
```bash
# ~/.marktoflow/.env (not tracked by git)
ANTHROPIC_API_KEY=...
GOOGLE_CLIENT_SECRET=...
```

### 3. Project .env for non-sensitive config
```bash
# .env (can be committed as .env.example)
MARKTOFLOW_LOG_LEVEL=DEBUG
MARKTOFLOW_WEBHOOK_PORT=8080
```

## Alternatives to .env Files

```bash
# Command line flags
marktoflow connect gmail --client-id xxx --client-secret yyy

# Shell exports
export SLACK_BOT_TOKEN=xoxb-xxx
marktoflow run workflow.md
```

## Troubleshooting

### Variables not loading
- File must be named `.env` (not `.env.gmail`)
- No spaces around `=` signs
- File in correct location

### "OAuth requires client credentials"
- Check `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` in .env
- Verify file location with `pwd`
