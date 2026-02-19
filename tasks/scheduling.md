# Scheduling & Background Tasks

Manage delayed and recurring workflow executions.

## Cron Task (`cron`)

Schedule a task to run based on a cron expression.

```yaml
- kind: cron
  params:
    expression: "0 0 * * *" # Daily at midnight
    workflow: "daily-sync"
```

## Queue Task (`queue`)

Offload heavy tasks to a background queue.

```yaml
- kind: queue
  params:
    queue: "image-processing"
    task:
      kind: http
      params:
        url: "https://slow.api.com/process"
```

## Job Task (`job`)

Manage long-running jobs that return success/failure asynchronously.

```yaml
- id: heavy_report
  kind: job
  params:
    action: "start"
    name: "quarterly-report"
```
