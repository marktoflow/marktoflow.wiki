# Triggers and Webhooks

Configure how workflows are triggered: schedules, webhooks, file watchers, and Slack Socket Mode.

---

## Trigger Types

```yaml
triggers:
  - type: schedule | webhook | file_watch | manual
    enabled: boolean
    config:
      <trigger-specific>
```

## Schedule Triggers

Cron-based scheduling:

```yaml
triggers:
  - type: schedule
    config:
      cron: "0 9 * * 1-5"          # Weekdays at 9 AM
      timezone: America/New_York     # Optional (default: UTC)
```

### Common Cron Patterns

| Pattern | Description |
|---------|-------------|
| `0 9 * * *` | Every day at 9 AM |
| `*/15 * * * *` | Every 15 minutes |
| `0 0 * * 0` | Every Sunday at midnight |
| `0 9 * * 1-5` | Weekdays at 9 AM |
| `0 0 1 * *` | First of every month |

## Webhook Triggers

HTTP endpoint triggers:

```yaml
triggers:
  - type: webhook
    config:
      path: /hooks/deploy
      method: POST
      secret: ${WEBHOOK_SECRET}
```

### Webhook Server

```bash
marktoflow serve --port 3000
marktoflow serve -w workflow.md      # Specific workflow
marktoflow serve -d /path            # Workflow directory
```

### Webhook Providers

| Provider | Auto-extracted Inputs | Verification |
|----------|----------------------|--------------|
| Slack | channel, text, user, thread_ts | URL verification, signature |
| Telegram | chat_id, text, message_id, from | Webhook setup |
| GitHub | action, repository, sender | Signature validation |
| Generic | Full payload as `payload` input | — |

### Expose to Internet

```bash
# Terminal 1
marktoflow serve --port 3000

# Terminal 2
ngrok http 3000
```

## Slack Socket Mode

Receive Slack events without a public URL:

```bash
export SLACK_APP_TOKEN="xapp-..."    # App-level token
export SLACK_BOT_TOKEN="xoxb-..."    # Bot token

marktoflow serve --socket
```

### Setup Steps

1. Enable Socket Mode in your Slack app settings
2. Create App-Level Token with `connections:write` scope
3. Add event subscriptions (message, app_mention)
4. Run `marktoflow serve --socket`

### Benefits
- No public URL or ngrok required
- Works behind firewalls
- Simpler development setup
- Real-time bidirectional communication

## File Watch Triggers

```yaml
triggers:
  - type: file_watch
    config:
      path: ./data
      pattern: "*.json"
      events: [create, update]
```

## Manual Triggers

```yaml
triggers:
  - type: manual
```

Run with: `marktoflow run workflow.md`

## Multiple Triggers

A workflow can have multiple triggers:

```yaml
triggers:
  - type: schedule
    config:
      cron: "0 9 * * 1-5"
  - type: webhook
    config:
      path: /hooks/manual
  - type: manual
```
