# Workflow Control Tasks

Manage workflow lifecycle and inter-workflow communication.

## Sub-Workflow (`sub_workflow`)

Trigger another workflow as a task within the current one.

```yaml
- name: call_cleanup
  kind: sub_workflow
  params:
    workflow: "user-cleanup"
    version: "v1.0"  # optional
    inputs:
      user_id: "{{input.user_id}}"
```

**Parameters:**
- `workflow` (required): Name of the workflow to execute
- `version` (optional): Version of the workflow to execute
- `inputs` (optional): Input data to pass to the sub-workflow

## Event Tasks (`event_emit`, `event_wait`)

Bridge communication between different workflow executions.

### Emit Event (`event_emit`)

```yaml
- kind: event_emit
  params:
    event_type: "payment_received"
    payload:
      order_id: "{{input.order_id}}"
      amount: "{{payment.amount}}"
    target: "workflow"  # optional: "workflow" or "external"
```

**Parameters:**
- `event_type` (required): Type of event to emit
- `payload` (optional): Event data payload
- `target` (optional): Event target ("workflow" for internal, "external" for webhooks)

### Wait for Event (`event_wait`)

```yaml
- name: wait_for_approval
  kind: event_wait
  params:
    event_type: "manager_approval"
    timeout: 300  # seconds (default: 300)
    condition: "event.workflow_id == workflow.id"  # optional
```

**Parameters:**
- `event_type` (required): Type of event to wait for
- `timeout` (optional): Timeout in seconds (default: 300)
- `condition` (optional): Condition expression to evaluate

## Wait Task (`wait`)

Pause execution for a specific duration or schedule.

### Duration-based Wait

```yaml
- kind: wait
  params:
    type: "duration"
    duration: "5m"  # Supports Go duration format: s, m, h
```

### Schedule-based Wait (Cron)

```yaml
- kind: wait
  params:
    type: "cron"
    schedule: "0 30 9 * * *"  # Daily at 9:30 AM
```

### Human-readable Schedule

```yaml
- kind: wait
  params:
    type: "schedule"
    schedule:
      frequency: "daily"
      time: "09:30"
```

```yaml
- kind: wait
  params:
    type: "schedule"
    schedule:
      frequency: "weekly"
      day: "monday"
      time: "14:00"
```

```yaml
- kind: wait
  params:
    type: "schedule"
    schedule:
      every: "30m"  # Every 30 minutes
```

**Parameters:**
- `type` (optional): "duration", "cron", or "schedule" (auto-detected if not specified)
- `duration` (for duration type): Duration string (e.g., "30s", "5m", "1h")
- `schedule` (for cron/schedule type): Cron expression or schedule configuration object
