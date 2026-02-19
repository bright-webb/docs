# Tasks Overview

Tasks are the individual units of work within a workflow. Each task performs a specific action and returns an output that can be used by subsequent tasks.

## Task Types

OpsNode includes several built-in task types:

### Communication

- [HTTP Request](/tasks/http): Interact with REST APIs.
- [Email](/tasks/email): Send emails via SMTP.
- [WebSocket](/tasks/websocket): Real-time communication.

### Storage & Data

- [Database](/tasks/database): Execute MySQL/MariaDB operations.
- [Storage](/tasks/storage): File management and cloud storage.
- [Cache](/tasks/cache): High-performance key-value storage.

### Logic & Flow

- [Condition](/tasks/condition): Branching and boolean logic.
- [Loop](/tasks/loop): Iteration over collections.
- [Parallel](/tasks/parallel): Concurrent task execution.
- [Wait](/tasks/wait): Pause execution for a set duration.

## Common Task Fields

All tasks support these standard configuration fields:

| Field        | Description                                         |
| :----------- | :-------------------------------------------------- |
| `id`         | Unique identifier for the task within the workflow. |
| `kind`       | The type of task (e.g., `http`, `db_select`).       |
| `params`     | Task-specific configuration parameters.             |
| `retry`      | Configuration for automatic retries on failure.     |
| `next_tasks` | IDs of tasks to execute if this task succeeds.      |
| `on_failure` | IDs of tasks to execute if this task fails.         |
