---
title: "Revoke a token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Revoke a token

Path: API Reference › Artifacts › Namespaces › Tokens

`DELETE /accounts/{account_id}/artifacts/namespaces/{namespace}/tokens/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/artifacts/namespaces/{namespace}/tokens/{id}`

Revokes an Artifacts repository token. Token IDs are resolved through an eventually consistent index, so revoking a token within about a second of creating it can return 404; retry after a short delay.

Accepted token permissions (at least one required): `Artifacts Edit`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`artifacts_tokens_revoke.path.account_id`; string, required) — Cloudflare account ID.
- `namespace` (`artifacts_tokens_revoke.path.namespace`; string, required) — Artifacts namespace name.
  - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$`
- `id` (`artifacts_tokens_revoke.path.id`; string, required) — Token ID. Must match /^[0-9a-z]{16}$/.
  - pattern: `^[0-9a-z]{16}$`

## Code samples

### cf CLI

```cf
cf artifacts namespaces tokens revoke <id> \
    --namespace <namespace>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/$NAMESPACE/tokens/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Token revoked.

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
    "id": "string"
  },
  "result_info": {
    "count": -9007199254740991,
    "cursor": "string",
    "per_page": -9007199254740991
  },
  "success": true
}
```

- `errors` (`artifacts_tokens_revoke.response.200.errors`; array of object, required)
  - `code` (`artifacts_tokens_revoke.response.200.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_revoke.response.200.errors.message`; string, required)
  - `documentation_url` (`artifacts_tokens_revoke.response.200.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_revoke.response.200.errors.source`; object, optional)
    - `pointer` (`artifacts_tokens_revoke.response.200.errors.source.pointer`; string, optional)
- `messages` (`artifacts_tokens_revoke.response.200.messages`; array of object, required)
  - `code` (`artifacts_tokens_revoke.response.200.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_revoke.response.200.messages.message`; string, required)
  - `documentation_url` (`artifacts_tokens_revoke.response.200.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_revoke.response.200.messages.source`; object, optional)
    - `pointer` (`artifacts_tokens_revoke.response.200.messages.source.pointer`; string, optional)
- `result` (`artifacts_tokens_revoke.response.200.result`; object, required)
  - `id` (`artifacts_tokens_revoke.response.200.result.id`; string, required)
- `success` (`artifacts_tokens_revoke.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`artifacts_tokens_revoke.response.200.result_info`; any of, optional)
  - every option has:
    - `count` (`<option>.count`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
    - `per_page` (`<option>.per_page`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - any of the following, each adding:
    - `object` (`artifacts_tokens_revoke.response.200.result_info.1`)
      - `cursor` (`artifacts_tokens_revoke.response.200.result_info.1.cursor`; string, required)
    - `object` (`artifacts_tokens_revoke.response.200.result_info.2`)
      - `page` (`artifacts_tokens_revoke.response.200.result_info.2.page`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_count` (`artifacts_tokens_revoke.response.200.result_info.2.total_count`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_pages` (`artifacts_tokens_revoke.response.200.result_info.2.total_pages`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`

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

- `errors` (`artifacts_tokens_revoke.response.401.errors`; array of object, required)
  - `code` (`artifacts_tokens_revoke.response.401.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_revoke.response.401.errors.message`; string, required)
  - `documentation_url` (`artifacts_tokens_revoke.response.401.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_revoke.response.401.errors.source`; object, optional)
    - `pointer` (`artifacts_tokens_revoke.response.401.errors.source.pointer`; string, optional)
- `messages` (`artifacts_tokens_revoke.response.401.messages`; array of object, required)
  - `code` (`artifacts_tokens_revoke.response.401.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_revoke.response.401.messages.message`; string, required)
  - `documentation_url` (`artifacts_tokens_revoke.response.401.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_revoke.response.401.messages.source`; object, optional)
    - `pointer` (`artifacts_tokens_revoke.response.401.messages.source.pointer`; string, optional)
- `result` (`artifacts_tokens_revoke.response.401.result`; object, required, nullable)
- `success` (`artifacts_tokens_revoke.response.401.success`; boolean, required)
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

- `errors` (`artifacts_tokens_revoke.response.403.errors`; array of object, required)
  - `code` (`artifacts_tokens_revoke.response.403.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_revoke.response.403.errors.message`; string, required)
  - `documentation_url` (`artifacts_tokens_revoke.response.403.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_revoke.response.403.errors.source`; object, optional)
    - `pointer` (`artifacts_tokens_revoke.response.403.errors.source.pointer`; string, optional)
- `messages` (`artifacts_tokens_revoke.response.403.messages`; array of object, required)
  - `code` (`artifacts_tokens_revoke.response.403.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_revoke.response.403.messages.message`; string, required)
  - `documentation_url` (`artifacts_tokens_revoke.response.403.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_revoke.response.403.messages.source`; object, optional)
    - `pointer` (`artifacts_tokens_revoke.response.403.messages.source.pointer`; string, optional)
- `result` (`artifacts_tokens_revoke.response.403.result`; object, required, nullable)
- `success` (`artifacts_tokens_revoke.response.403.success`; boolean, required)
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

- `errors` (`artifacts_tokens_revoke.response.404.errors`; array of object, required)
  - `code` (`artifacts_tokens_revoke.response.404.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_revoke.response.404.errors.message`; string, required)
  - `documentation_url` (`artifacts_tokens_revoke.response.404.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_revoke.response.404.errors.source`; object, optional)
    - `pointer` (`artifacts_tokens_revoke.response.404.errors.source.pointer`; string, optional)
- `messages` (`artifacts_tokens_revoke.response.404.messages`; array of object, required)
  - `code` (`artifacts_tokens_revoke.response.404.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_revoke.response.404.messages.message`; string, required)
  - `documentation_url` (`artifacts_tokens_revoke.response.404.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_revoke.response.404.messages.source`; object, optional)
    - `pointer` (`artifacts_tokens_revoke.response.404.messages.source.pointer`; string, optional)
- `result` (`artifacts_tokens_revoke.response.404.result`; object, required, nullable)
- `success` (`artifacts_tokens_revoke.response.404.success`; boolean, required)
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

- `errors` (`artifacts_tokens_revoke.response.500.errors`; array of object, required)
  - `code` (`artifacts_tokens_revoke.response.500.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_revoke.response.500.errors.message`; string, required)
  - `documentation_url` (`artifacts_tokens_revoke.response.500.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_revoke.response.500.errors.source`; object, optional)
    - `pointer` (`artifacts_tokens_revoke.response.500.errors.source.pointer`; string, optional)
- `messages` (`artifacts_tokens_revoke.response.500.messages`; array of object, required)
  - `code` (`artifacts_tokens_revoke.response.500.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_tokens_revoke.response.500.messages.message`; string, required)
  - `documentation_url` (`artifacts_tokens_revoke.response.500.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_tokens_revoke.response.500.messages.source`; object, optional)
    - `pointer` (`artifacts_tokens_revoke.response.500.messages.source.pointer`; string, optional)
- `result` (`artifacts_tokens_revoke.response.500.result`; object, required, nullable)
- `success` (`artifacts_tokens_revoke.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/artifacts/namespaces/tokens/methods/revoke/index.md
