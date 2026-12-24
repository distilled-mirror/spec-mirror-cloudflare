---
title: "Fork a repository"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fork a repository

Path: API Reference › Artifacts › Namespaces › Repos

`POST /accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}/fork`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}/fork`

Forks a source repository into a new repository.

Accepted token permissions (at least one required): `Artifacts Edit`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`artifacts_repos_fork.path.account_id`; string, required) — Cloudflare account ID.
- `namespace` (`artifacts_repos_fork.path.namespace`; string, required) — Artifacts namespace name.
  - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$`
- `name` (`artifacts_repos_fork.path.name`; string, required) — Repository name.
  - pattern: `^[a-zA-Z0-9][a-zA-Z0-9._-]*$`

## Request body

_Required._

- `name` (`artifacts_repos_fork.name`; string, required)
  - maxLength: `256` · pattern: `^[a-zA-Z0-9][a-zA-Z0-9._-]*$`
- `default_branch_only` (`artifacts_repos_fork.default_branch_only`; boolean, optional)
- `description` (`artifacts_repos_fork.description`; string, optional)
  - maxLength: `1024`
- `read_only` (`artifacts_repos_fork.read_only`; boolean, optional)

## Example request

```json
{
  "default_branch_only": true,
  "description": "string",
  "name": "string",
  "read_only": true
}
```

## Code samples

### cf CLI

```cf
cf artifacts namespaces repos fork <name> \
    --namespace <namespace> \
    --target-name <target-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/$NAMESPACE/repos/$NAME/fork \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>"}'
```

## Responses

### 201

Repository forked.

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
    "default_branch": "string",
    "description": "string",
    "id": "string",
    "name": "string",
    "objects": -9007199254740991,
    "remote": "string",
    "token": "string"
  },
  "result_info": {
    "count": -9007199254740991,
    "cursor": "string",
    "per_page": -9007199254740991
  },
  "success": true
}
```

- `errors` (`artifacts_repos_fork.response.201.errors`; array of object, required)
  - `code` (`artifacts_repos_fork.response.201.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.201.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.201.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.201.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.201.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_fork.response.201.messages`; array of object, required)
  - `code` (`artifacts_repos_fork.response.201.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.201.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.201.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.201.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.201.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_fork.response.201.result`; object, required)
  - `default_branch` (`artifacts_repos_fork.response.201.result.default_branch`; string, required)
  - `description` (`artifacts_repos_fork.response.201.result.description`; string, required, nullable)
  - `id` (`artifacts_repos_fork.response.201.result.id`; string, required)
  - `name` (`artifacts_repos_fork.response.201.result.name`; string, required)
  - `objects` (`artifacts_repos_fork.response.201.result.objects`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `remote` (`artifacts_repos_fork.response.201.result.remote`; string, required)
  - `token` (`artifacts_repos_fork.response.201.result.token`; string, required)
- `success` (`artifacts_repos_fork.response.201.success`; boolean, required)
  - one of `true`
- `result_info` (`artifacts_repos_fork.response.201.result_info`; any of, optional)
  - every option has:
    - `count` (`<option>.count`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
    - `per_page` (`<option>.per_page`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - any of the following, each adding:
    - `object` (`artifacts_repos_fork.response.201.result_info.1`)
      - `cursor` (`artifacts_repos_fork.response.201.result_info.1.cursor`; string, required)
    - `object` (`artifacts_repos_fork.response.201.result_info.2`)
      - `page` (`artifacts_repos_fork.response.201.result_info.2.page`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_count` (`artifacts_repos_fork.response.201.result_info.2.total_count`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_pages` (`artifacts_repos_fork.response.201.result_info.2.total_pages`; integer, required)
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

- `errors` (`artifacts_repos_fork.response.400.errors`; array of object, required)
  - `code` (`artifacts_repos_fork.response.400.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.400.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.400.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.400.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.400.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_fork.response.400.messages`; array of object, required)
  - `code` (`artifacts_repos_fork.response.400.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.400.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.400.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.400.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.400.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_fork.response.400.result`; object, required, nullable)
- `success` (`artifacts_repos_fork.response.400.success`; boolean, required)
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

- `errors` (`artifacts_repos_fork.response.401.errors`; array of object, required)
  - `code` (`artifacts_repos_fork.response.401.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.401.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.401.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.401.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.401.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_fork.response.401.messages`; array of object, required)
  - `code` (`artifacts_repos_fork.response.401.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.401.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.401.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.401.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.401.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_fork.response.401.result`; object, required, nullable)
- `success` (`artifacts_repos_fork.response.401.success`; boolean, required)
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

- `errors` (`artifacts_repos_fork.response.403.errors`; array of object, required)
  - `code` (`artifacts_repos_fork.response.403.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.403.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.403.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.403.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.403.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_fork.response.403.messages`; array of object, required)
  - `code` (`artifacts_repos_fork.response.403.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.403.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.403.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.403.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.403.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_fork.response.403.result`; object, required, nullable)
- `success` (`artifacts_repos_fork.response.403.success`; boolean, required)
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

- `errors` (`artifacts_repos_fork.response.404.errors`; array of object, required)
  - `code` (`artifacts_repos_fork.response.404.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.404.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.404.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.404.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.404.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_fork.response.404.messages`; array of object, required)
  - `code` (`artifacts_repos_fork.response.404.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.404.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.404.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.404.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.404.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_fork.response.404.result`; object, required, nullable)
- `success` (`artifacts_repos_fork.response.404.success`; boolean, required)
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

- `errors` (`artifacts_repos_fork.response.409.errors`; array of object, required)
  - `code` (`artifacts_repos_fork.response.409.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.409.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.409.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.409.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.409.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_fork.response.409.messages`; array of object, required)
  - `code` (`artifacts_repos_fork.response.409.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.409.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.409.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.409.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.409.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_fork.response.409.result`; object, required, nullable)
- `success` (`artifacts_repos_fork.response.409.success`; boolean, required)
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

- `Retry-After` (`artifacts_repos_fork.response.429.header.Retry-After`; string, optional) — Seconds until the daily UTC quota window resets.

Body:

- `errors` (`artifacts_repos_fork.response.429.errors`; array of object, required)
  - `code` (`artifacts_repos_fork.response.429.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.429.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.429.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.429.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.429.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_fork.response.429.messages`; array of object, required)
  - `code` (`artifacts_repos_fork.response.429.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.429.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.429.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.429.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.429.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_fork.response.429.result`; object, required, nullable)
- `success` (`artifacts_repos_fork.response.429.success`; boolean, required)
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

- `errors` (`artifacts_repos_fork.response.500.errors`; array of object, required)
  - `code` (`artifacts_repos_fork.response.500.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.500.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.500.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.500.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.500.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_fork.response.500.messages`; array of object, required)
  - `code` (`artifacts_repos_fork.response.500.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.500.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.500.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.500.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.500.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_fork.response.500.result`; object, required, nullable)
- `success` (`artifacts_repos_fork.response.500.success`; boolean, required)
  - one of `false`

### 503

Service unavailable.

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

- `errors` (`artifacts_repos_fork.response.503.errors`; array of object, required)
  - `code` (`artifacts_repos_fork.response.503.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.503.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.503.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.503.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.503.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_fork.response.503.messages`; array of object, required)
  - `code` (`artifacts_repos_fork.response.503.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_fork.response.503.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_fork.response.503.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_fork.response.503.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_fork.response.503.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_fork.response.503.result`; object, required, nullable)
- `success` (`artifacts_repos_fork.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/artifacts/namespaces/repos/methods/fork/index.md
