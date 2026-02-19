# Runtime Tasks

Runtime tasks manage the execution environment, logging, and output of your workflow.

## Log Task (`log`)

Record custom messages to the execution log.

```yaml
- kind: log
  params:
    message: "Starting user validation for ${input.email}"
    level: "info" # info, warn, error
```

## Context Tasks (`context`, `set_context`)

Manage the execution state (task context).

```yaml
- kind: set_context
  params:
    user_role: "admin"
    valid_until: "${tasks.calc.output.time}"
```

## Response Task (`response`)

Define the final output returned by the workflow API call.

```yaml
- kind: response
  params:
    status: "success"
    data:
      user: "${tasks.get_user.output.row}"
      token: "${tasks.gen_token.output.jwt}"
```

## Input Validation (`validate_input`)

Enforce data types and required fields for incoming triggers.

```yaml
- kind: validate_input
  params:
    rules:
      email: "required|email"
      amount: "required|numeric|min:1"
```
