# HTTP Tasks

The HTTP task enables you to call REST APIs, webhooks, and external services with built-in retry logic, authentication, and error handling.

<Note>
HTTP tasks support all standard HTTP methods (GET, POST, PUT, DELETE, PATCH) with automatic JSON parsing, custom headers, and various authentication methods.
</Note>

## Basic Configuration

```yaml
- name: "api_call"
  kind: "http"
  params:
    url: "https://api.example.com/endpoint"
    method: "GET"  # GET, POST, PUT, DELETE, PATCH, HEAD, OPTIONS
    timeout: 30    # Request timeout in seconds
```

## Parameters Reference

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `url` | string | Yes | Target endpoint URL |
| `method` | string | No | HTTP method (default: GET) |
| `headers` | object | No | Custom HTTP headers |
| `body` | object/string | No | Request body (JSON or raw) |
| `timeout` | integer | No | Timeout in seconds (default: 30) |
| `max_retries` | integer | No | Maximum retry attempts (default: 0) |
| `retry_delay` | string | No | Delay between retries (e.g., "5s") |

## Authentication

### Bearer Token Authentication

```yaml
- name: "authenticated_request"
  kind: "http"
  params:
    url: "https://api.example.com/protected"
    method: "GET"
    headers:
      Authorization: "Bearer {{secrets.API_TOKEN}}"
      Content-Type: "application/json"
```

### Basic Authentication

```yaml
- name: "basic_auth_request"
  kind: "http"
  params:
    url: "https://api.example.com/basic"
    method: "GET"
    headers:
      Authorization: "Basic {{secrets.BASIC_AUTH_TOKEN}}"
```

### API Key Authentication

```yaml
- name: "api_key_request"
  kind: "http"
  params:
    url: "https://api.example.com/data"
    method: "GET"
    headers:
      X-API-Key: "{{secrets.API_KEY}}"
      User-Agent: "OpsNode/1.0"
```

## Request Examples

### GET Request with Query Parameters

```yaml
- name: "fetch_users"
  kind: "http"
  params:
    url: "https://api.example.com/users"
    method: "GET"
    headers:
      Authorization: "Bearer {{secrets.API_TOKEN}}"
    # Query parameters are included in the URL
    # url: "https://api.example.com/users?page={{input.page}}&limit={{input.limit}}"
```

### POST Request with JSON Body

```yaml
- name: "create_user"
  kind: "http"
  params:
    url: "https://api.example.com/users"
    method: "POST"
    headers:
      Authorization: "Bearer {{secrets.API_TOKEN}}"
      Content-Type: "application/json"
    body:
      name: "{{input.name}}"
      email: "{{input.email}}"
      role: "user"
      metadata:
        source: "opsnode"
        created_at: "{{now()}}"
```

### PUT Request for Updates

```yaml
- name: "update_user"
  kind: "http"
  params:
    url: "https://api.example.com/users/{{input.user_id}}"
    method: "PUT"
    headers:
      Authorization: "Bearer {{secrets.API_TOKEN}}"
      Content-Type: "application/json"
    body:
      name: "{{input.name}}"
      email: "{{input.email}}"
      updated_at: "{{now()}}"
```

### DELETE Request

```yaml
- name: "delete_user"
  kind: "http"
  params:
    url: "https://api.example.com/users/{{input.user_id}}"
    method: "DELETE"
    headers:
      Authorization: "Bearer {{secrets.API_TOKEN}}"
```

## Advanced Features

### Retry Logic with Exponential Backoff

```yaml
- name: "resilient_api_call"
  kind: "http"
  params:
    url: "https://unreliable-api.example.com/data"
    method: "GET"
    headers:
      Authorization: "Bearer {{secrets.API_TOKEN}}"
    timeout: 10
    max_retries: 3
    retry_delay: "2s"  # Will use exponential backoff: 2s, 4s, 8s
```

### File Upload (Form Data)

```yaml
- name: "upload_file"
  kind: "http"
  params:
    url: "https://api.example.com/upload"
    method: "POST"
    headers:
      Authorization: "Bearer {{secrets.API_TOKEN}}"
      Content-Type: "multipart/form-data"
    body:
      file: "{{input.file_data}}"
      filename: "{{input.filename}}"
      description: "Uploaded via OpsNode"
```

### Webhook Calls

```yaml
- name: "send_webhook"
  kind: "http"
  params:
    url: "{{input.webhook_url}}"
    method: "POST"
    headers:
      Content-Type: "application/json"
      X-Webhook-Source: "opsnode"
      X-Webhook-Timestamp: "{{now()}}"
    body:
      event: "user.created"
      data:
        user_id: "{{input.user_id}}"
        email: "{{input.email}}"
        timestamp: "{{now()}}"
```

## Response Handling

### HTTP Task Output

```json
{
  "status_code": 200,
  "headers": {
    "content-type": "application/json",
    "x-ratelimit-remaining": "99"
  },
  "body": {
    "id": 123,
    "name": "John Doe",
    "email": "john@example.com"
  },
  "execution_time": "245ms"
}
```

### Using Response Data in Subsequent Tasks

```yaml
- name: "fetch_user"
  kind: "http"
  params:
    url: "https://api.example.com/users/{{input.user_id}}"
    method: "GET"
    headers:
      Authorization: "Bearer {{secrets.API_TOKEN}}"

- name: "send_notification"
  kind: "http"
  params:
    url: "https://notifications.example.com/send"
    method: "POST"
    headers:
      Authorization: "Bearer {{secrets.NOTIFICATION_TOKEN}}"
      Content-Type: "application/json"
    body:
      to: "{{tasks.fetch_user.output.body.email}}"
      subject: "Welcome {{tasks.fetch_user.output.body.name}}"
      message: "Your account has been activated"
```

## Error Handling

### Conditional Execution Based on Status Code

```yaml
- name: "api_call_with_fallback"
  kind: "http"
  params:
    url: "https://primary-api.example.com/data"
    method: "GET"
    headers:
      Authorization: "Bearer {{secrets.PRIMARY_API_TOKEN}}"
  condition: "{{output.status_code >= 200 && output.status_code < 300}}"
  on_success: "process_data"
  on_failure: "try_backup_api"

- name: "try_backup_api"
  kind: "http"
  params:
    url: "https://backup-api.example.com/data"
    method: "GET"
    headers:
      Authorization: "Bearer {{secrets.BACKUP_API_TOKEN}}"

- name: "process_data"
  kind: "transform"
  params:
    type: "map"
    mapping:
      processed_data: "{{tasks.api_call_with_fallback.output.body || tasks.try_backup_api.output.body}}"
```

### Error Response Handling

```yaml
- name: "handle_api_errors"
  kind: "http"
  params:
    url: "https://api.example.com/risky-endpoint"
    method: "POST"
    body:
      data: "{{input.data}}"
  on_failure: "log_error"

- name: "log_error"
  kind: "log"
  params:
    level: "error"
    message: "API call failed: {{tasks.handle_api_errors.output.body.error || 'Unknown error'}}"
    context:
      status_code: "{{tasks.handle_api_errors.output.status_code}}"
      url: "https://api.example.com/risky-endpoint"
```

## Real-world Examples

### Stripe Payment Processing

```yaml
- name: "process_payment"
  kind: "http"
  params:
    url: "https://api.stripe.com/v1/charges"
    method: "POST"
    headers:
      Authorization: "Bearer {{secrets.STRIPE_SECRET_KEY}}"
      Content-Type: "application/x-www-form-urlencoded"
    body:
      amount: "{{input.amount * 100}}"  # Convert to cents
      currency: "usd"
      customer: "{{input.customer_id}}"
      description: "Order #{{input.order_id}}"
      metadata:
        order_id: "{{input.order_id}}"
        workflow_id: "{{workflow.id}}"
```

### Slack Notification

```yaml
- name: "send_slack_notification"
  kind: "http"
  params:
    url: "https://hooks.slack.com/services/{{secrets.SLACK_WEBHOOK_PATH}}"
    method: "POST"
    headers:
      Content-Type: "application/json"
    body:
      channel: "#alerts"
      username: "OpsNode Bot"
      icon_emoji: ":robot_face:"
      text: "Workflow completed successfully"
      attachments:
        - color: "good"
          title: "{{workflow.name}}"
          fields:
            - title: "Execution ID"
              value: "{{execution.id}}"
              short: true
            - title: "Duration"
              value: "{{execution.duration}}"
              short: true
```

### GitHub API Integration

```yaml
- name: "create_github_issue"
  kind: "http"
  params:
    url: "https://api.github.com/repos/{{input.repo_owner}}/{{input.repo_name}}/issues"
    method: "POST"
    headers:
      Authorization: "token {{secrets.GITHUB_TOKEN}}"
      Accept: "application/vnd.github.v3+json"
      User-Agent: "OpsNode-Bot/1.0"
    body:
      title: "{{input.issue_title}}"
      body: "{{input.issue_description}}"
      labels: ["bug", "automated"]
      assignees: ["{{input.assignee}}"]
```

### SendGrid Email via API

```yaml
- name: "send_email_sendgrid"
  kind: "http"
  params:
    url: "https://api.sendgrid.com/v3/mail/send"
    method: "POST"
    headers:
      Authorization: "Bearer {{secrets.SENDGRID_API_KEY}}"
      Content-Type: "application/json"
    body:
      personalizations:
        - to:
            - email: "{{input.recipient_email}}"
              name: "{{input.recipient_name}}"
          subject: "{{input.subject}}"
      from:
        email: "noreply@company.com"
        name: "Company Name"
      content:
        - type: "text/html"
          value: "{{input.html_content}}"
```

## Integration Patterns

### API Chain with Data Flow

```yaml
name: "user-onboarding-chain"
type: "flow"
version: "1.0"

tasks:
  # 1. Create user in CRM
  - name: "create_crm_user"
    kind: "http"
    params:
      url: "https://crm-api.example.com/users"
      method: "POST"
      headers:
        Authorization: "Bearer {{secrets.CRM_API_TOKEN}}"
        Content-Type: "application/json"
      body:
        name: "{{input.name}}"
        email: "{{input.email}}"
        source: "website"

  # 2. Add to mailing list
  - name: "add_to_mailchimp"
    kind: "http"
    params:
      url: "https://{{secrets.MAILCHIMP_DC}}.api.mailchimp.com/3.0/lists/{{secrets.MAILCHIMP_LIST_ID}}/members"
      method: "POST"
      headers:
        Authorization: "apikey {{secrets.MAILCHIMP_API_KEY}}"
        Content-Type: "application/json"
      body:
        email_address: "{{input.email}}"
        status: "subscribed"
        merge_fields:
          FNAME: "{{input.name}}"
          CRM_ID: "{{tasks.create_crm_user.output.body.id}}"

  # 3. Send welcome email
  - name: "send_welcome_email"
    kind: "http"
    params:
      url: "https://api.sendgrid.com/v3/mail/send"
      method: "POST"
      headers:
        Authorization: "Bearer {{secrets.SENDGRID_API_KEY}}"
        Content-Type: "application/json"
      body:
        personalizations:
          - to:
              - email: "{{input.email}}"
                name: "{{input.name}}"
            subject: "Welcome to our platform!"
        from:
          email: "welcome@company.com"
          name: "Company Team"
        template_id: "{{secrets.WELCOME_TEMPLATE_ID}}"
        dynamic_template_data:
          name: "{{input.name}}"
          crm_id: "{{tasks.create_crm_user.output.body.id}}"

  # 4. Log successful onboarding
  - name: "log_onboarding"
    kind: "http"
    params:
      url: "https://analytics.example.com/events"
      method: "POST"
      headers:
        Authorization: "Bearer {{secrets.ANALYTICS_TOKEN}}"
        Content-Type: "application/json"
      body:
        event: "user_onboarded"
        user_id: "{{tasks.create_crm_user.output.body.id}}"
        properties:
          email: "{{input.email}}"
          name: "{{input.name}}"
          mailchimp_id: "{{tasks.add_to_mailchimp.output.body.id}}"
          timestamp: "{{now()}}"
```

## Best Practices

### Security
- Store API keys and tokens in secrets, never in YAML
- Use HTTPS URLs for all external API calls
- Implement proper authentication headers
- Validate SSL certificates (enabled by default)

### Performance
- Set appropriate timeouts for external services
- Use retry logic for unreliable APIs
- Implement exponential backoff for retries
- Consider rate limiting for high-volume APIs

### Reliability
- Handle different HTTP status codes appropriately
- Implement fallback mechanisms for critical APIs
- Log API responses for debugging
- Use conditional execution based on response status

### Monitoring
- Log API call durations and status codes
- Monitor rate limit headers
- Track API error rates
- Set up alerts for API failures

---

*HTTP tasks are the backbone of modern integrations, enabling seamless communication with external services and APIs.*
