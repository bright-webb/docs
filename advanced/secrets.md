# Secrets Management

OpsNode provides multiple ways to manage sensitive information like API keys, database passwords, and tokens.

## How Secrets Work

OpsNode supports two main approaches for secret management:

1. **Environment Variables**: Direct access to environment variables
2. **Configuration Workflows**: Secrets stored in config-type workflows
3. **Secret Task**: Explicit secret retrieval with caching

## Accessing Secrets

### Environment Variables

Access environment variables directly in your workflow templates:

```yaml
- name: call_api
  kind: http
  params:
    url: "https://api.example.com/data"
    headers:
      Authorization: "Bearer {{env.EXTERNAL_API_TOKEN}}"
```

### Secret Task

Use the `secret` task to retrieve secrets with optional caching:

```yaml
- name: get_api_key
  kind: secret
  params:
    provider: "env"
    name: "STRIPE_API_KEY"
    cache_ttl: "10m"  # optional caching
    default: "fallback_value"  # optional fallback

- name: call_stripe
  kind: http
  params:
    url: "https://api.stripe.com/v1/charges"
    headers:
      Authorization: "Bearer {{get_api_key.value}}"
```

### Configuration Workflows

Store secrets in config-type workflows and access them via the secret task:

```yaml
- name: get_db_config
  kind: secret
  params:
    provider: "config"
    ref: "database-secrets"
    key: "connection.password"  # dot-path access
    cache_ttl: "5m"

- name: connect_db
  kind: db_query
  params:
    host: "{{get_db_config.value}}"
    # ... other params
```

## Secret Providers

### Environment Provider

```yaml
- name: get_secret
  kind: secret
  params:
    provider: "env"
    name: "SECRET_NAME"
    default: "fallback_if_not_found"  # optional
    cache_ttl: "15m"  # optional
```

### Config Provider

```yaml
- name: get_secret
  kind: secret
  params:
    provider: "config"
    ref: "my-secrets-config"  # config workflow name
    key: "nested.secret.path"  # optional dot-path
    cache_ttl: "10m"  # optional
```

## JWT Secrets

For JWT operations, secrets can be specified directly in task parameters:

```yaml
- name: generate_token
  kind: jwt
  params:
    action: "generate"
    secret: "env:JWT_SECRET"  # environment variable
    claims:
      user_id: "{{input.user_id}}"
```

## Security Features

### Caching
- Secrets can be cached in memory with configurable TTL
- Reduces external calls and improves performance
- Cache is cleared on process restart

### Fallback Values
- Environment variables support default fallback values
- Prevents workflow failures when secrets are missing

### Dot-Path Access
- Config workflows support nested secret access
- Use dot notation: `database.connection.password`

## Best Practices

1. **Environment Variables**: Use for simple secrets and local development
2. **Config Workflows**: Use for complex, structured secret configurations
3. **Caching**: Enable caching for frequently accessed secrets
4. **Fallbacks**: Provide sensible defaults where appropriate
5. **Rotation**: Update secrets in environment or config workflows as needed

## Limitations

- **No Built-in Encryption**: Secrets are stored as plain text in config workflows
- **No External Providers**: No integration with HashiCorp Vault, AWS Secrets Manager, etc.
- **No UI Management**: Secrets must be managed via environment variables or config workflows
- **No Access Control**: All workflows can access any secret they reference

## Example: Complete Secret Management

```yaml
name: "API Integration with Secrets"
type: "flow"
tasks:
  # Get API key from environment
  - name: get_api_key
    kind: secret
    params:
      provider: "env"
      name: "EXTERNAL_API_KEY"
      cache_ttl: "30m"
  
  # Get database config from config workflow
  - name: get_db_config
    kind: secret
    params:
      provider: "config"
      ref: "database-config"
      key: "production.connection_string"
      cache_ttl: "10m"
  
  # Use secrets in HTTP call
  - name: fetch_data
    kind: http
    params:
      url: "https://api.example.com/data"
      headers:
        Authorization: "Bearer {{get_api_key.value}}"
        X-Database: "{{get_db_config.value}}"
```
