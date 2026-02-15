# Integrations Overview

38 native SDK integrations with TypeScript types, retry logic, and input validation.

---

## Available Integrations

| Category | Services |
|----------|----------|
| **Communication** | Slack, Teams, Discord, Telegram, WhatsApp, Twilio |
| **Email** | Gmail, Outlook, SendGrid, Mailchimp |
| **Google Workspace** | Sheets, Calendar, Drive, Docs |
| **Project Management** | Jira, Linear, Asana, Trello, Monday.com |
| **Knowledge** | Notion, Confluence |
| **Developer** | GitHub, GitLab, Airtable |
| **CRM & Sales** | HubSpot, Salesforce, Intercom |
| **Payments** | Stripe, Shopify |
| **Support** | Zendesk |
| **Monitoring** | PagerDuty, Sentry |
| **Scheduling** | Calendly |
| **Storage** | Dropbox, AWS S3 |
| **Databases** | Supabase, PostgreSQL, MySQL |
| **Universal** | HTTP client (any REST/GraphQL API) |
| **AI Agents** | Claude, Copilot, Codex, OpenAI, Ollama, VLLM |

## Configuration Pattern

All integrations follow the same pattern:

```yaml
tools:
  <name>:
    sdk: '<package-name>'
    auth:
      <credentials>
    options:
      <config>
```

## Quick Examples

### Slack
```yaml
tools:
  slack:
    sdk: '@slack/web-api'
    auth:
      token: '${SLACK_BOT_TOKEN}'

steps:
  - action: slack.chat.postMessage
    inputs:
      channel: '#general'
      text: 'Hello!'
```

### GitHub
```yaml
tools:
  github:
    sdk: '@octokit/rest'
    auth:
      token: '${GITHUB_TOKEN}'

steps:
  - action: github.issues.create
    inputs:
      owner: myorg
      repo: myrepo
      title: 'New issue'
```

### Jira
```yaml
tools:
  jira:
    sdk: 'jira.js'
    auth:
      host: '${JIRA_HOST}'
      email: '${JIRA_EMAIL}'
      api_token: '${JIRA_API_TOKEN}'

steps:
  - action: jira.issueSearch.searchForIssuesUsingJql
    inputs:
      jql: 'project = PROJ AND status = "In Progress"'
```

### Gmail
```yaml
tools:
  gmail:
    sdk: 'google-gmail'
    auth:
      client_id: '${GOOGLE_CLIENT_ID}'
      client_secret: '${GOOGLE_CLIENT_SECRET}'
      refresh_token: '${GOOGLE_REFRESH_TOKEN}'

steps:
  - action: gmail.users.messages.send
    inputs:
      to: 'user@example.com'
      subject: 'Notification'
      body: 'Hello from marktoflow!'
```

### PostgreSQL
```yaml
tools:
  db:
    sdk: 'pg'
    auth:
      host: localhost
      port: 5432
      database: mydb
      user: postgres
      password: '${DB_PASSWORD}'

steps:
  - action: db.query
    inputs:
      text: 'SELECT * FROM users WHERE active = true'
```

### HTTP (Any REST API)
```yaml
tools:
  api:
    sdk: 'http'
    options:
      base_url: 'https://api.example.com'
    auth:
      type: 'bearer'
      token: '${API_TOKEN}'

steps:
  - action: api.get
    inputs:
      path: '/users'
      query:
        status: active
```

## Reliability Features

All integrations include:

- **Automatic retries** with exponential backoff
- **Circuit breaker** protection (5 failures → open circuit)
- **Input validation** with Zod schemas
- **Timeout handling** (configurable per step)
- **Error normalization** with structured error objects

## OAuth Setup

For services requiring OAuth (Gmail, Outlook, Google Suite):

```bash
marktoflow connect gmail
marktoflow connect outlook
```

This launches an interactive OAuth flow and saves tokens to `.marktoflow/credentials/`.

## See Also

- [[AI Agents]] — AI agent integrations
- [[REST API Guide]] — HTTP/GraphQL integration
- [[MCP Integration]] — Model Context Protocol
- [[Environment Setup]] — Configure credentials
