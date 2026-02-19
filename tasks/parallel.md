# Parallel Task

The Parallel task allows you to execute multiple tasks concurrently, significantly reducing the total execution time of a workflow.

## Configuration

The task kind for Parallel is `parallel`.

### Parameters

| Parameter        | Type    | Required | Description                                                                         |
| :--------------- | :------ | :------- | :---------------------------------------------------------------------------------- |
| `tasks`          | array   | Yes      | An array of task objects to be executed in parallel.                               |
| `max_concurrency`| integer | No       | Maximum number of tasks to run concurrently. Default: all tasks run in parallel.  |
| `wait_for_all`   | boolean | No       | Whether to wait for all tasks to complete. Default: `true`.                        |

## Examples

### Basic Parallel Execution

```yaml
- name: fetch_all_data
  kind: parallel
  params:
    tasks:
      - name: github_stats
        kind: http
        params:
          url: "https://api.github.com/stats"
          method: GET
      - name: slack_stats
        kind: http
        params:
          url: "https://api.slack.com/stats"
          method: GET
```

### Parallel with Concurrency Control

```yaml
- name: process_batch
  kind: parallel
  params:
    max_concurrency: 3
    wait_for_all: true
    tasks:
      - name: process_item_1
        kind: log
        params:
          message: "Processing item 1"
      - name: process_item_2
        kind: log
        params:
          message: "Processing item 2"
      - name: process_item_3
        kind: log
        params:
          message: "Processing item 3"
      - name: process_item_4
        kind: log
        params:
          message: "Processing item 4"
```

### Mixed Task Types

```yaml
- name: parallel_operations
  kind: parallel
  params:
    tasks:
      - name: fetch_user_data
        kind: http
        params:
          url: "https://api.example.com/users/{{input.user_id}}"
          method: GET
      - name: log_operation
        kind: log
        params:
          level: info
          message: "Starting parallel operations for user {{input.user_id}}"
      - name: update_status
        kind: db_update
        config_ref: "mysql-config"
        params:
          table: "user_status"
          data:
            last_activity: "{{now()}}"
          where:
            user_id: "{{input.user_id}}"
```

## Task Context

Each parallel task has access to:

- `parallel_task_index`: The index of the current task (0-based)
- `parallel_total_tasks`: Total number of parallel tasks
- All variables from the parent workflow context

## Output Structure

The parallel task returns detailed results for each sub-task:

```yaml
{
  "total_tasks": 3,
  "successful_tasks": 2,
  "failed_tasks": 1,
  "max_concurrency": 3,
  "wait_for_all": true,
  "results": [
    {
      "task_index": 0,
      "task_name": "fetch_user_data",
      "task_kind": "http",
      "success": true,
      "duration": "150ms",
      "output": { ... }
    },
    {
      "task_index": 1,
      "task_name": "log_operation", 
      "task_kind": "log",
      "success": true,
      "duration": "5ms",
      "output": { ... }
    },
    {
      "task_index": 2,
      "task_name": "update_status",
      "task_kind": "db_update", 
      "success": false,
      "duration": "200ms",
      "error": "Connection timeout"
    }
  ],
  "errors": [
    {
      "task_index": 2,
      "task_name": "update_status",
      "task_kind": "db_update",
      "error": "Connection timeout"
    }
  ]
}
```

## Error Handling

- By default, the parallel task succeeds even if some sub-tasks fail when `wait_for_all` is true
- Failed tasks are reported in the `errors` array of the output
- Individual task errors don't stop other parallel tasks from executing
- The overall execution time is determined by the slowest task
