# Database Tasks

OpsNode provides several database task types for interacting with MySQL/MariaDB databases.

## Task Kinds

- `db_query`: Execute raw SQL queries (read-only by default in strict mode).
- `db_select`: Fluent builder for SELECT operations.
- `db_insert`: Fluent builder for INSERT operations.
- `db_update`: Fluent builder for UPDATE operations.
- `db_delete`: Fluent builder for DELETE operations.

## Configuration

All database tasks require a `config_ref` which points to a database connection configuration.

### Parameters (Common)

| Parameter    | Type   | Required | Description                         |
| :----------- | :----- | :------- | :---------------------------------- |
| `config_ref` | string | Yes      | Reference to the DB connection.     |
| `table`      | string | Yes\*    | Table name (required for builders). |
| `query`      | string | Yes\*    | Raw SQL (required for `db_query`).  |

## Examples

### Fluent SELECT

```yaml
- id: get_user
  kind: db_select
  config_ref: production_db
  params:
    table: users
    where: "email = '${input.email}'"
    limit: 1
```

### Raw Query

```yaml
- id: custom_stats
  kind: db_query
  config_ref: analytics_db
  params:
    query: "SELECT COUNT(*) as total FROM sessions WHERE user_id = ?"
    args:
      0: "${variables.user_id}"
```

### INSERT with Duplicate Check

```yaml
- id: add_user
  kind: db_insert
  config_ref: main_db
  params:
    table: users
    fields:
      name: "${input.name}"
      email: "${input.email}"
    check:
      where: "email = '${input.email}'"
      message: "User already exists"
```

## Output

- `rows`: Slice of result rows (for SELECT/Query).
- `row_count`: Number of rows returned.
- `rows_affected`: Number of rows affected (for mutations).
- `last_insert_id`: The ID of the last inserted record.
