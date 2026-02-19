# Loop Task

The Loop task allows you to iterate over collections or execute tasks repeatedly based on conditions. It supports both `foreach` and `while` loop types.

## Configuration

The task kind for Loop is `loop`.

### Parameters

| Parameter        | Type         | Required | Description                                                  |
| :--------------- | :----------- | :------- | :----------------------------------------------------------- |
| `type`           | string       | Yes      | Loop type: `foreach` or `while`                             |
| `items`          | array/string | Yes*     | Collection to iterate over (required for `foreach`)         |
| `condition`      | string       | Yes*     | Condition expression (required for `while`)                 |
| `task`           | string       | Yes      | The task type to execute in each iteration                  |
| `concurrency`    | integer      | No       | Number of parallel iterations. Default: `1`                 |
| `max_iterations` | integer      | No       | Safety limit for iterations. Default: `1000`               |
| `item_var`       | string       | No       | Variable name for current item. Default: `loop_item`       |
| `index_var`      | string       | No       | Variable name for current index. Default: `loop_index`     |

*Required depending on loop type

## Examples

### Foreach Loop

```yaml
- name: process_users
  kind: loop
  params:
    type: foreach
    items: "{{tasks.fetch_users.output.users}}"
    task: http
    url: "https://api.example.com/notify"
    method: POST
    body:
      user_id: "{{loop_item.id}}"
```

### Foreach Loop with Concurrency

```yaml
- name: parallel_processing
  kind: loop
  params:
    type: foreach
    items: "{{input.items}}"
    task: log
    concurrency: 3
    message: "Processing item: {{loop_item}}"
```

### While Loop

```yaml
- name: poll_until_ready
  kind: loop
  params:
    type: while
    condition: "{{context.status}} != 'ready'"
    max_iterations: 10
    task: http
    url: "https://api.example.com/status"
    method: GET
```

### Custom Variable Names

```yaml
- name: custom_vars_loop
  kind: loop
  params:
    type: foreach
    items: "{{input.data}}"
    task: log
    item_var: current_item
    index_var: current_index
    message: "Item {{current_index}}: {{current_item}}"
```

## Special Variables

Inside loop iterations, you have access to:

- `loop_item` (or custom `item_var`): The current item in the iteration
- `loop_index` (or custom `index_var`): The current 0-based index
- `loop_first`: Boolean indicating if this is the first iteration
- `loop_last`: Boolean indicating if this is the last iteration (foreach only)
- `loop_iteration`: The current iteration number (1-based, while loops)

## Task Parameters

Any additional parameters in the loop task (beyond the loop control parameters) are passed to the sub-task being executed. This allows you to configure the sub-task directly within the loop definition.
