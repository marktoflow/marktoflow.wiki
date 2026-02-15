# REST API Guide

Connect to any REST or GraphQL API using the built-in HTTP client.

---

## Features

- All HTTP methods: GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS
- Multiple auth types: Bearer, Basic, API Key
- GraphQL support
- Automatic JSON parsing
- Query parameters
- Custom headers
- Configurable timeouts
- Error handling with retries

## Basic Usage

### GET Request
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
      path: '/users/123'
    output_variable: user
```

### POST Request
```yaml
- action: api.post
  inputs:
    path: '/users'
    body:
      name: 'John Doe'
      email: 'john@example.com'
  output_variable: created_user
```

### Query Parameters
```yaml
- action: api.get
  inputs:
    path: '/users'
    query:
      status: 'active'
      limit: 10
  output_variable: users
```

## Authentication

### Bearer Token
```yaml
auth:
  type: 'bearer'
  token: '${API_TOKEN}'
```

### Basic Auth
```yaml
auth:
  type: 'basic'
  username: '${API_USERNAME}'
  password: '${API_PASSWORD}'
```

### API Key
```yaml
auth:
  type: 'api-key'
  api_key: '${API_KEY}'
  api_key_header: 'X-API-Key'    # Optional, default: X-API-Key
```

## GraphQL Support

```yaml
tools:
  graphql:
    sdk: 'http'
    options:
      base_url: 'https://api.example.com/graphql'
    auth:
      type: 'bearer'
      token: '${GRAPHQL_TOKEN}'

steps:
  - action: graphql.query
    inputs:
      query: |
        query GetUser($id: ID!) {
          user(id: $id) {
            id
            name
            email
          }
        }
      variables:
        id: 'user-123'
    output_variable: user_data
```

## Multiple APIs

```yaml
tools:
  github_api:
    sdk: 'http'
    options:
      base_url: 'https://api.github.com'
    auth:
      type: 'bearer'
      token: '${GITHUB_TOKEN}'

  stripe_api:
    sdk: 'http'
    options:
      base_url: 'https://api.stripe.com/v1'
    auth:
      type: 'bearer'
      token: '${STRIPE_SECRET_KEY}'
```

## Response Structure

```typescript
{
  status: number;       // HTTP status code
  statusText: string;   // "OK", "Not Found", etc.
  headers: object;      // Response headers
  data: any;            // Parsed response body
  ok: boolean;          // True if status 2xx
  url: string;          // Final URL
}
```

Access: `{{ response.data.name }}`, `{{ response.status }}`

## Error Handling

```yaml
- action: api.get
  inputs:
    path: '/data/123'
    timeout: 5000
  output_variable: data
  error_handling:
    action: 'continue'
    max_retries: 3
    retry_delay_seconds: 2
```

## Available Methods

| Method | Action | Description |
|--------|--------|-------------|
| GET | `api.get` | Retrieve data |
| POST | `api.post` | Create resource |
| PUT | `api.put` | Update resource |
| PATCH | `api.patch` | Partial update |
| DELETE | `api.delete` | Delete resource |
| HEAD | `api.head` | Headers only |
| request | `api.request` | Custom method |
