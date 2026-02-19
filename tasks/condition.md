# Condition Task

The Condition task allows you to branch your workflow logic based on boolean expressions.

## Configuration

The task kind is `condition`.

### Fields

You must provide one of the following fields in the task `params`:

| Field       | Description                                    |
| :---------- | :--------------------------------------------- |
| `if`        | Executes logic if the expression is **true**.  |
| `unless`    | Executes logic if the expression is **false**. |
| `condition` | Alias for `if`.                                |

## Examples

### Complex Logic Branching

```yaml
- name: check_amount
  kind: condition
  params:
    if: "variables.total_amount > 1000 && input.priority == 'high'"
```

## Usage in Workflows

Condition tasks are often used in conjunction with `next_task` or `on_failure` to create branching paths.

```yaml
- name: check_status
  kind: condition
  params:
    if: "input.status == 'active'"
  next_task:
    - active_handler
  on_failure:
    - inactive_handler
```

## Output

The task returns a `condition_met` boolean in its output.

- `condition_met`: `true` if the condition was satisfied, `false` otherwise.
