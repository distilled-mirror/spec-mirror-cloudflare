---
title: "Get a repository"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a repository

Path: API Reference › Artifacts › Namespaces › Repos

`GET /accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}`

Returns repository metadata.

Accepted token permissions (at least one required): `Artifacts Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`artifacts_repos_get.path.account_id`; string, required) — Cloudflare account ID.
- `namespace` (`artifacts_repos_get.path.namespace`; string, required) — Artifacts namespace name.
  - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$`
- `name` (`artifacts_repos_get.path.name`; string, required) — Repository name.
  - pattern: `^[a-zA-Z0-9][a-zA-Z0-9._-]*$`

## Code samples

### cf CLI

```cf
cf artifacts namespaces repos get <name> \
    --namespace <namespace>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/$NAMESPACE/repos/$NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Repository.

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
    "created_at": "2019-08-24T14:15:22Z",
    "default_branch": "string",
    "description": "string",
    "id": "string",
    "last_push_at": "2019-08-24T14:15:22Z",
    "name": "string",
    "read_only": true,
    "remote": "string",
    "source": "string",
    "updated_at": "2019-08-24T14:15:22Z"
  },
  "result_info": {
    "count": -9007199254740991,
    "cursor": "string",
    "per_page": -9007199254740991
  },
  "success": true
}
```

- `errors` (`artifacts_repos_get.response.200.errors`; array of object, required)
  - `code` (`artifacts_repos_get.response.200.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_get.response.200.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_get.response.200.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_get.response.200.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_get.response.200.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_get.response.200.messages`; array of object, required)
  - `code` (`artifacts_repos_get.response.200.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_get.response.200.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_get.response.200.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_get.response.200.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_get.response.200.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_get.response.200.result`; object, required)
  - `created_at` (`artifacts_repos_get.response.200.result.created_at`; string, required)
    - format: `date-time` · pattern: `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`
  - `default_branch` (`artifacts_repos_get.response.200.result.default_branch`; string, required) — Default branch name. Must not contain '..' and must not end with '/' or '.'.
  - `description` (`artifacts_repos_get.response.200.result.description`; string, required, nullable)
  - `id` (`artifacts_repos_get.response.200.result.id`; string, required)
  - `last_push_at` (`artifacts_repos_get.response.200.result.last_push_at`; string, required, nullable)
    - format: `date-time` · pattern: `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`
  - `name` (`artifacts_repos_get.response.200.result.name`; string, required)
  - `read_only` (`artifacts_repos_get.response.200.result.read_only`; boolean, required)
  - `remote` (`artifacts_repos_get.response.200.result.remote`; string, required)
  - `source` (`artifacts_repos_get.response.200.result.source`; string, required, nullable)
  - `updated_at` (`artifacts_repos_get.response.200.result.updated_at`; string, required)
    - format: `date-time` · pattern: `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`
- `success` (`artifacts_repos_get.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`artifacts_repos_get.response.200.result_info`; any of, optional)
  - every option has:
    - `count` (`<option>.count`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
    - `per_page` (`<option>.per_page`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - any of the following, each adding:
    - `object` (`artifacts_repos_get.response.200.result_info.1`)
      - `cursor` (`artifacts_repos_get.response.200.result_info.1.cursor`; string, required)
    - `object` (`artifacts_repos_get.response.200.result_info.2`)
      - `page` (`artifacts_repos_get.response.200.result_info.2.page`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_count` (`artifacts_repos_get.response.200.result_info.2.total_count`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_pages` (`artifacts_repos_get.response.200.result_info.2.total_pages`; integer, required)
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

- `errors` (`artifacts_repos_get.response.400.errors`; array of object, required)
  - `code` (`artifacts_repos_get.response.400.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_get.response.400.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_get.response.400.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_get.response.400.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_get.response.400.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_get.response.400.messages`; array of object, required)
  - `code` (`artifacts_repos_get.response.400.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_get.response.400.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_get.response.400.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_get.response.400.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_get.response.400.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_get.response.400.result`; object, required, nullable)
- `success` (`artifacts_repos_get.response.400.success`; boolean, required)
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

- `errors` (`artifacts_repos_get.response.401.errors`; array of object, required)
  - `code` (`artifacts_repos_get.response.401.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_get.response.401.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_get.response.401.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_get.response.401.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_get.response.401.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_get.response.401.messages`; array of object, required)
  - `code` (`artifacts_repos_get.response.401.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_get.response.401.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_get.response.401.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_get.response.401.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_get.response.401.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_get.response.401.result`; object, required, nullable)
- `success` (`artifacts_repos_get.response.401.success`; boolean, required)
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

- `errors` (`artifacts_repos_get.response.403.errors`; array of object, required)
  - `code` (`artifacts_repos_get.response.403.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_get.response.403.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_get.response.403.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_get.response.403.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_get.response.403.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_get.response.403.messages`; array of object, required)
  - `code` (`artifacts_repos_get.response.403.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_get.response.403.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_get.response.403.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_get.response.403.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_get.response.403.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_get.response.403.result`; object, required, nullable)
- `success` (`artifacts_repos_get.response.403.success`; boolean, required)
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

- `errors` (`artifacts_repos_get.response.404.errors`; array of object, required)
  - `code` (`artifacts_repos_get.response.404.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_get.response.404.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_get.response.404.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_get.response.404.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_get.response.404.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_get.response.404.messages`; array of object, required)
  - `code` (`artifacts_repos_get.response.404.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_get.response.404.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_get.response.404.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_get.response.404.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_get.response.404.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_get.response.404.result`; object, required, nullable)
- `success` (`artifacts_repos_get.response.404.success`; boolean, required)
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

- `errors` (`artifacts_repos_get.response.409.errors`; array of object, required)
  - `code` (`artifacts_repos_get.response.409.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_get.response.409.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_get.response.409.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_get.response.409.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_get.response.409.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_get.response.409.messages`; array of object, required)
  - `code` (`artifacts_repos_get.response.409.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_get.response.409.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_get.response.409.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_get.response.409.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_get.response.409.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_get.response.409.result`; object, required, nullable)
- `success` (`artifacts_repos_get.response.409.success`; boolean, required)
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

- `errors` (`artifacts_repos_get.response.500.errors`; array of object, required)
  - `code` (`artifacts_repos_get.response.500.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_get.response.500.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_get.response.500.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_get.response.500.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_get.response.500.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_get.response.500.messages`; array of object, required)
  - `code` (`artifacts_repos_get.response.500.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_get.response.500.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_get.response.500.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_get.response.500.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_get.response.500.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_get.response.500.result`; object, required, nullable)
- `success` (`artifacts_repos_get.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/artifacts/namespaces/repos/methods/get/index.md
