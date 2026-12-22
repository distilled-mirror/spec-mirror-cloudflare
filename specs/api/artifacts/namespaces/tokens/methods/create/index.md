---
title: "Create a repository token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a repository token

Path: API Reference › Artifacts › Namespaces › Tokens

`POST /accounts/{account_id}/artifacts/namespaces/{namespace}/tokens`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/artifacts/namespaces/{namespace}/tokens`

Creates a scoped Git token for a repository.

Accepted token permissions (at least one required): `Artifacts Edit`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`artifacts_tokens_create.path.account_id`; string, required) — Cloudflare account ID.
- `namespace` (`artifacts_tokens_create.path.namespace`; string, required) — Artifacts namespace name.
  - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$`

## Request body

_Required._

- `repo` (`artifacts_tokens_create.repo`; string, required)
  - pattern: `^[a-zA-Z0-9][a-zA-Z0-9._-]*$`
- `scope` (`artifacts_tokens_create.scope`; string, optional)
  - one of `"read"`, `"write"`
- `ttl` (`artifacts_tokens_create.ttl`; integer, optional)
  - maximum: `31536000` · minimum: `60`

## Example request

```json
{
  "repo": "string",
  "scope": "read",
  "ttl": 60
}
```

## Code samples

### cf CLI

```cf
cf artifacts namespaces tokens create <namespace> \
    --repo <repo>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/$NAMESPACE/tokens \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"repo":"<repo>"}'
```

## Responses

### 201

Token created.

#### Example

```json
{
  "errors": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {
    "expires_at": "2019-08-24T14:15:22Z",
    "id": "string",
    "plaintext": "string",
    "scope": "read"
  },
  "result_info": {
    "count": -9007199254740991,
    "cursor": "string",
    "per_page": -9007199254740991
  },
  "success": true
}
```

- `errors` (`artifacts_tokens_create.response.201.errors`; array of object, required)
  - `code` (`artifacts_tokens_create.response.201.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.201.errors.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.201.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.201.errors.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.201.errors.source.pointer`; string, optional)
- `messages` (`artifacts_tokens_create.response.201.messages`; array of object, required)
  - `code` (`artifacts_tokens_create.response.201.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.201.messages.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.201.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.201.messages.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.201.messages.source.pointer`; string, optional)
- `result` (`artifacts_tokens_create.response.201.result`; object, required)
  - `expires_at` (`artifacts_tokens_create.response.201.result.expires_at`; string, required)
    - format: `date-time` · pattern: `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`
  - `id` (`artifacts_tokens_create.response.201.result.id`; string, required)
  - `plaintext` (`artifacts_tokens_create.response.201.result.plaintext`; string, required)
  - `scope` (`artifacts_tokens_create.response.201.result.scope`; string, required)
    - one of `"read"`, `"write"`
- `success` (`artifacts_tokens_create.response.201.success`; boolean, required)
  - one of `true`
- `result_info` (`artifacts_tokens_create.response.201.result_info`; any of, optional)
  - every option has:
    - `count` (`<option>.count`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
    - `per_page` (`<option>.per_page`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - any of the following, each adding:
    - `object` (`artifacts_tokens_create.response.201.result_info.1`)
      - `cursor` (`artifacts_tokens_create.response.201.result_info.1.cursor`; string, required)
    - `object` (`artifacts_tokens_create.response.201.result_info.2`)
      - `page` (`artifacts_tokens_create.response.201.result_info.2.page`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_count` (`artifacts_tokens_create.response.201.result_info.2.total_count`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_pages` (`artifacts_tokens_create.response.201.result_info.2.total_pages`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`artifacts_tokens_create.response.400.errors`; array of object, required)
  - `code` (`artifacts_tokens_create.response.400.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.400.errors.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.400.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.400.errors.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.400.errors.source.pointer`; string, optional)
- `messages` (`artifacts_tokens_create.response.400.messages`; array of object, required)
  - `code` (`artifacts_tokens_create.response.400.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.400.messages.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.400.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.400.messages.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.400.messages.source.pointer`; string, optional)
- `result` (`artifacts_tokens_create.response.400.result`; object, required, nullable)
- `success` (`artifacts_tokens_create.response.400.success`; boolean, required)
  - one of `false`

### 401

Authentication required.

#### Example

```json
{
  "errors": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`artifacts_tokens_create.response.401.errors`; array of object, required)
  - `code` (`artifacts_tokens_create.response.401.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.401.errors.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.401.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.401.errors.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.401.errors.source.pointer`; string, optional)
- `messages` (`artifacts_tokens_create.response.401.messages`; array of object, required)
  - `code` (`artifacts_tokens_create.response.401.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.401.messages.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.401.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.401.messages.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.401.messages.source.pointer`; string, optional)
- `result` (`artifacts_tokens_create.response.401.result`; object, required, nullable)
- `success` (`artifacts_tokens_create.response.401.success`; boolean, required)
  - one of `false`

### 403

Insufficient permissions.

#### Example

```json
{
  "errors": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`artifacts_tokens_create.response.403.errors`; array of object, required)
  - `code` (`artifacts_tokens_create.response.403.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.403.errors.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.403.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.403.errors.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.403.errors.source.pointer`; string, optional)
- `messages` (`artifacts_tokens_create.response.403.messages`; array of object, required)
  - `code` (`artifacts_tokens_create.response.403.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.403.messages.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.403.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.403.messages.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.403.messages.source.pointer`; string, optional)
- `result` (`artifacts_tokens_create.response.403.result`; object, required, nullable)
- `success` (`artifacts_tokens_create.response.403.success`; boolean, required)
  - one of `false`

### 404

Resource not found.

#### Example

```json
{
  "errors": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`artifacts_tokens_create.response.404.errors`; array of object, required)
  - `code` (`artifacts_tokens_create.response.404.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.404.errors.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.404.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.404.errors.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.404.errors.source.pointer`; string, optional)
- `messages` (`artifacts_tokens_create.response.404.messages`; array of object, required)
  - `code` (`artifacts_tokens_create.response.404.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.404.messages.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.404.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.404.messages.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.404.messages.source.pointer`; string, optional)
- `result` (`artifacts_tokens_create.response.404.result`; object, required, nullable)
- `success` (`artifacts_tokens_create.response.404.success`; boolean, required)
  - one of `false`

### 409

Operation conflict.

#### Example

```json
{
  "errors": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`artifacts_tokens_create.response.409.errors`; array of object, required)
  - `code` (`artifacts_tokens_create.response.409.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.409.errors.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.409.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.409.errors.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.409.errors.source.pointer`; string, optional)
- `messages` (`artifacts_tokens_create.response.409.messages`; array of object, required)
  - `code` (`artifacts_tokens_create.response.409.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.409.messages.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.409.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.409.messages.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.409.messages.source.pointer`; string, optional)
- `result` (`artifacts_tokens_create.response.409.result`; object, required, nullable)
- `success` (`artifacts_tokens_create.response.409.success`; boolean, required)
  - one of `false`

### 429

Too many requests.

#### Example

```json
{
  "errors": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": false
}
```

Headers:

- `Retry-After` (`artifacts_tokens_create.response.429.header.Retry-After`; string, optional) — Seconds until the daily UTC quota window resets.

Body:

- `errors` (`artifacts_tokens_create.response.429.errors`; array of object, required)
  - `code` (`artifacts_tokens_create.response.429.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.429.errors.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.429.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.429.errors.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.429.errors.source.pointer`; string, optional)
- `messages` (`artifacts_tokens_create.response.429.messages`; array of object, required)
  - `code` (`artifacts_tokens_create.response.429.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.429.messages.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.429.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.429.messages.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.429.messages.source.pointer`; string, optional)
- `result` (`artifacts_tokens_create.response.429.result`; object, required, nullable)
- `success` (`artifacts_tokens_create.response.429.success`; boolean, required)
  - one of `false`

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "messages": [
    {
      "code": -9007199254740991,
      "documentation_url": "http://example.com",
      "message": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`artifacts_tokens_create.response.500.errors`; array of object, required)
  - `code` (`artifacts_tokens_create.response.500.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.500.errors.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.500.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.500.errors.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.500.errors.source.pointer`; string, optional)
- `messages` (`artifacts_tokens_create.response.500.messages`; array of object, required)
  - `code` (`artifacts_tokens_create.response.500.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_create.response.500.messages.message`; string, required)
  - `documentation_url` (`artifacts_tokens_create.response.500.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_create.response.500.messages.source`; object, optional)
    - `pointer` (`artifacts_tokens_create.response.500.messages.source.pointer`; string, optional)
- `result` (`artifacts_tokens_create.response.500.result`; object, required, nullable)
- `success` (`artifacts_tokens_create.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/artifacts/namespaces/tokens/methods/create/index.md
