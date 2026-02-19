# Security & Crypto Tasks

Secure your workflows with encryption, hashing, and token management.

## Crypto Task (`crypto`)

Perform hashing, HMAC, random generation, and bcrypt operations.

### Hash Operations

```yaml
- name: hash_data
  kind: crypto
  params:
    action: "hash"
    algorithm: "sha256"  # sha256, sha512, md5 (default: sha256)
    data: "{{input.password}}"
```

### HMAC Operations

```yaml
- name: create_hmac
  kind: crypto
  params:
    action: "hmac"
    algorithm: "sha256"  # sha256, sha512 (default: sha256)
    data: "{{input.message}}"
    secret: "{{secret.hmac_key}}"
```

### Random Generation

```yaml
- name: generate_random
  kind: crypto
  params:
    action: "random"
    length: 32  # bytes (default: 32)
    encoding: "hex"  # hex, base64 (default: hex)
```

### Bcrypt Password Hashing

```yaml
- name: hash_password
  kind: crypto
  params:
    action: "bcrypt_hash"
    password: "{{input.password}}"
    cost: 12  # bcrypt cost (4-31, default: 10)
```

### Bcrypt Password Verification

```yaml
- name: verify_password
  kind: crypto
  params:
    action: "bcrypt_verify"
    password: "{{input.password}}"
    hash: "{{user.password_hash}}"
```

**Supported Actions:**
- `hash`: Generate hash using SHA256, SHA512, or MD5
- `hmac`: Generate HMAC with secret key
- `random`: Generate cryptographically secure random data
- `bcrypt_hash`: Hash passwords using bcrypt
- `bcrypt_verify`: Verify passwords against bcrypt hashes

## JWT Task (`jwt`)

Generate and verify JSON Web Tokens.

### Generate JWT

```yaml
- name: create_token
  kind: jwt
  params:
    action: "generate"
    secret: "env:JWT_SECRET"  # or direct secret string
    claims:
      sub: "{{input.user_id}}"
      email: "{{input.email}}"
      exp: 3600  # expiry in seconds (optional)
    generate_refresh: true  # optional: also generate refresh token
```

### Validate JWT

```yaml
- name: verify_token
  kind: jwt
  params:
    action: "validate"
    secret: "env:JWT_SECRET"
    token: "{{input.token}}"
```

**Parameters:**
- `action` (required): "generate" or "validate"
- `secret` (required): JWT secret key or "env:VARIABLE_NAME"
- `claims` (for generate): Map of JWT claims
- `token` (for validate): JWT token to verify
- `generate_refresh` (optional): Generate both access and refresh tokens

## Secret Task (`secret`)

Retrieve secrets from environment variables or configuration workflows.

### Environment Variable Secret

```yaml
- name: get_api_key
  kind: secret
  params:
    provider: "env"
    name: "STRIPE_API_KEY"
    default: "fallback_value"  # optional fallback
    cache_ttl: "10m"  # optional caching
```

### Configuration Workflow Secret

```yaml
- name: get_db_config
  kind: secret
  params:
    provider: "config"
    ref: "database-config"  # config workflow name/slug
    key: "connection.password"  # optional dot-path key
    cache_ttl: "5m"  # optional caching
```

**Parameters:**
- `provider` (required): "env" or "config"
- `name` (for env): Environment variable name
- `ref` (for config): Configuration workflow reference
- `key` (optional): Dot-path key for nested config values
- `default` (optional): Fallback value if secret not found
- `cache_ttl` (optional): Cache duration (e.g., "10m", "1h")
