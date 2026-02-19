# Data & Storage Tasks

Manage files, caches, and complex data transformations.

## Storage Task (`storage`)

Interact with AWS S3 cloud storage for file upload and download operations.

### Upload File

```yaml
- name: upload_file
  kind: storage
  params:
    action: "upload"
    bucket: "my-bucket"
    key: "uploads/user_{{input.id}}.jpg"
    data: "{{input.base64_file_data}}"  # base64 encoded file data
  config_ref: "aws-s3-config"
```

### Download File

```yaml
- name: download_file
  kind: storage
  params:
    action: "download"
    bucket: "my-bucket"
    key: "uploads/user_{{input.id}}.jpg"
  config_ref: "aws-s3-config"
```

**Parameters:**
- `action` (required): "upload" or "download"
- `bucket` (required): S3 bucket name
- `key` (required): S3 object key/path
- `data` (for upload): Base64 encoded file data
- `config_ref` (required): AWS S3 configuration workflow reference

**Output:**
- Upload: `bucket`, `key`, `url`, `size`, `content_type`
- Download: `bucket`, `key`, `data` (base64), `size`, `content_type`

## Cache Tasks (`cache`)

High-performance Redis-based caching with advanced operations.

### Basic Cache Operations

```yaml
# Set cache value
- name: cache_user
  kind: cache
  params:
    action: "set"
    key: "user_{{input.user_id}}"
    value: "{{user_data}}"
    ttl: "1h"  # optional: time to live
  config_ref: "redis-config"  # optional: uses managed Redis if not provided
```

```yaml
# Get cache value with fallback
- name: get_user
  kind: cache
  params:
    action: "get"
    key: "user_{{input.user_id}}"
    fallback: "fetch_user_from_db"  # optional: task to run on cache miss
    ttl: "30m"  # optional: TTL for fallback result
```

```yaml
# Delete cache entry
- name: clear_user
  kind: cache
  params:
    action: "delete"
    key: "user_{{input.user_id}}"
```

### Advanced Cache Operations

```yaml
# Atomic increment
- name: increment_counter
  kind: cache
  params:
    action: "increment"
    key: "page_views_{{input.page_id}}"
    amount: 1  # optional: default 1
    ttl: "24h"  # optional
```

```yaml
# Compare and set
- name: update_if_unchanged
  kind: cache
  params:
    action: "compare_and_set"
    key: "config_version"
    expected: "{{current_version}}"
    new_value: "{{new_version}}"
    ttl: "1h"
```

```yaml
# Set only if key doesn't exist
- name: create_session
  kind: cache
  params:
    action: "set_if_not_exists"
    key: "session_{{input.session_id}}"
    value: "{{session_data}}"
    ttl: "2h"
```

**Supported Actions:**
- `get`: Retrieve cached value (with optional fallback)
- `set`: Store value in cache
- `delete`: Remove cache entry
- `increment`: Atomically increment numeric value
- `decrement`: Atomically decrement numeric value
- `compare_and_set`: Atomic compare-and-swap operation
- `set_if_not_exists`: Set value only if key doesn't exist

## Transform Task (`transform`)

Apply data mapping and transformations using template engine.

```yaml
- name: map_user_data
  kind: transform
  params:
    type: "map"
    mapping:
      user_id: "{{user.id}}"
      full_name: "{{user.first_name}} {{user.last_name}}"
      email: "{{user.profile.email}}"
      is_active: "{{user.status == 'active'}}"
      created_date: "{{user.created_at}}"
```

**Parameters:**
- `type` (required): "map" (only supported type currently)
- `mapping` (required): Object mapping target keys to source templates

**Features:**
- Template variable substitution using `{{variable}}` syntax
- Access nested object properties with dot notation
- Support for expressions and comparisons
- Automatic type conversion and validation
