# Variables & Expressions

OpsNode uses a powerful expression evaluator to allow dynamic workflows.

## Variable Sources

You can access data from various sources using the `${source.key}` syntax:

- **input**: Data passed when triggering the workflow. E.g., `${input.user_id}`.
- **variables**: Workflow-level variables. E.g., `${variables.base_url}`.
- **tasks**: Output from previous tasks. E.g., `${tasks.fetch_user.output.email}`.
- **secrets**: Secure environment variables. E.g., `${secrets.DB_PASSWORD}`.

## Expression Syntax

Beyond simple substitution, you can use logical and comparison operators in `condition` tasks or `if` parameters:

- **Comparison**: `==`, `!=`, `>`, `<`, `>=`, `<=`
- **Logical**: `&&`, `||`, `!`
- **Math**: `+`, `-`, `*`, `/`

### Example

```yaml
- id: validate
  kind: condition
  params:
    if: "input.age >= 18 && input.country == 'US'"
```

## Dot Notation

Deeply nested data can be accessed using standard dot notation:
`${tasks.api_call.output.body.user.profile.full_name}`
