# Webhooks

Webhooks allow external systems to trigger OpsNode workflows in real-time.

## Incoming Webhooks

Each workflow with a `webhook` trigger is assigned a unique URL. When a POST request is sent to this URL, OpsNode triggers the workflow execution.

### Webhook Trigger Configuration

```yaml
name: "GitHub Push Handler"
type: "flow"
triggers:
  - type: webhook
    path: "/github-push"
tasks:
  - name: log_webhook_data
    kind: log
    params:
      level: info
      message: "Received webhook: {{input}}"
  
  - name: respond
    kind: response
    params:
      data:
        status: "success"
        message: "Webhook processed"
```

### Webhook URL Format

Webhooks are accessible at:
- **Dynamic path**: `POST https://your-opsnode.com{path}` (e.g., `/github-push`)
- **Standard trigger**: `POST https://your-opsnode.com/api/triggers/{workflow-slug}`

### Webhook Input Data

The webhook request body is available as `{{input}}` in your workflow tasks:

```yaml
tasks:
  - name: process_github_event
    kind: transform
    params:
      type: "map"
      mapping:
        repository: "{{input.repository.name}}"
        branch: "{{input.ref}}"
        commits: "{{input.commits}}"
```

## Outgoing Webhooks

You can use the [HTTP Task](/tasks/http) to send webhooks to other services as part of your workflow.

```yaml
- name: notify_slack
  kind: http
  params:
    url: "{{secret.slack_webhook_url}}"
    method: "POST"
    headers:
      Content-Type: "application/json"
    body:
      text: "Workflow {{workflow.name}} completed successfully!"
      channel: "#deployments"
```

## Callback Webhooks

Configure automatic callbacks for workflow lifecycle events:

```yaml
name: "Deployment Workflow"
type: "flow"
callback:
  url: "https://your-app.com/webhooks/opsnode"
  secret: "your-webhook-secret"
  events:
    - "workflow.started"
    - "workflow.completed" 
    - "workflow.failed"
  timeout_seconds: 30
  max_retries: 3
tasks:
  # Your workflow tasks...
```

**Callback Events:**
- `workflow.started`: When workflow execution begins
- `workflow.completed`: When workflow finishes successfully
- `workflow.failed`: When workflow encounters an error

## Security

Webhooks can be secured using:

- **Project Settings**: Configure webhook URL and secret in project settings
- **Signature Validation**: Validate HMAC signatures (e.g., from GitHub or Stripe)
- **Token Verification**: Verify tokens passed in headers or query parameters

### Project Webhook Configuration

```json
{
  "webhook_url": "https://external-service.com/notify",
  "webhook_secret": "your-secret-key"
}
```

## Supported Trigger Types

Currently supported trigger types:
- `webhook`: HTTP POST triggers with custom paths
- `cron`: Scheduled execution using cron expressions  
- `event`: Event-driven triggers via `/api/events` endpoint

**Note**: Only `webhook` triggers are fully implemented. Other trigger types are planned for future releases.
