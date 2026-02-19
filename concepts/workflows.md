# Workflows

Workflows are the heart of OpsNode. They define a sequence of tasks to be executed based on triggers or manual calls.

## Structure

A workflow is defined in YAML and consists of the following top-level fields:

| Field         | Required | Description                                                     |
| :------------ | :------- | :-------------------------------------------------------------- |
| `name`        | Yes      | Human-readable name of the workflow (used as identifier).       |
| `type`        | Yes      | Workflow type: `workflow` for task flows, `config` for configs. |
| `version`     | Yes      | Workflow version (e.g., `"1.0"`).                               |
| `description` | No       | Brief description of what the workflow does.                    |
| `tasks`       | Yes\*    | Array of task definitions (\*required for `type: workflow`).    |
| `triggers`    | No       | Array of triggers (webhook, cron, event).                       |
| `callback`    | No       | Callback configuration for workflow events.                     |


## Task Definition

Each task in the `tasks` array has the following structure:

```yaml
- name: task_name
  kind: task_type
  params:
    # Task-specific configuration
  config_ref: config_workflow_name # Optional: reference to config workflow
  next_task: next_task_name # Optional: task to run after this one
  on_success: success_task_name # Optional: task to run on success
  on_failure: failure_task_name # Optional: task to run on failure
  broadcast: # Optional: broadcast to WebSocket channel
    channel: channel_name
    event: event_type
    data:
      # Event payload data
  condition: "{{ expression }}" # Optional: conditional execution
```

### Common Task Fields

| Field        | Description                                                 |
| :----------- | :---------------------------------------------------------- |
| `name`       | Unique identifier for the task within the workflow.         |
| `kind`       | Task type (e.g., `http`, `db_query`, `email`, `log`).       |
| `params`     | Task-specific configuration parameters.                     |
| `config_ref` | Reference to a config workflow (for reusable configs).      |
| `next_task`  | Name of the next task to execute.                           |
| `on_success` | Task to execute on successful completion.                   |
| `on_failure` | Task to execute if this task fails.                         |
| `broadcast`  | Configuration for broadcasting events to WebSocket clients. |
| `condition`  | Expression that determines if task should execute.          |

## Triggering Workflows

Workflows can be triggered via:

1. **API**: `POST /api/workflows/{name-or-slug}/execute`

   ```bash
   curl -X POST https://your-opsnode.com/api/workflows/user-onboarding/execute \
     -H "Authorization: Bearer YOUR_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"variables": {"user_id": 123}}'
   ```

2. **SDK**: Using the OpsNode SDK in your preferred language

   ```php
   $client->workflows->run('user-onboarding', ['user_id' => 123]);
   ```

3. **CLI**: Using the OpsNode CLI

   ```bash
   opsnode workflow run user-onboarding
   ```

4. **Triggers**: Automated triggers configured in the workflow
   - **Webhook**: Trigger on HTTP requests to a specific path
   - **Cron**: Schedule-based execution (e.g., daily reports)
   - **Event**: Trigger on system events (e.g., user.created)

## Example Workflow

```yaml
name: user-onboarding
type: workflow
version: "1.0"
description: Send welcome email and setup user account

tasks:
  - name: fetch_user
    kind: db_query
    params:
      query: "SELECT * FROM users WHERE id = {{ input.user_id }}"
    next_task: send_welcome_email

  - name: send_welcome_email
    kind: email
    config_ref: smtp_config
    params:
      to: "{{ tasks.fetch_user.output.rows.0.email }}"
      subject: "Welcome to OpsNode!"
      path: "https://yourapp.com/templates/welcome.html"
    broadcast:
      channel: "user.{{ input.user_id }}"
      event: "onboarding.email_sent"
      data:
        user_id: "{{ input.user_id }}"
```
