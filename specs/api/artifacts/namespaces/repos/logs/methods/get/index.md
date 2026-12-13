---
title: "Read commit history"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Read commit history

Path: API Reference › Artifacts › Namespaces › Repos › Logs

`GET /accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}/log`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}/log`

Returns commit metadata walking backwards from a ref, branch, tag, or HEAD.

Accepted token permissions (at least one required): `Artifacts Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`artifacts_repos_log_get.path.account_id`; string, required) — Cloudflare account ID.
- `namespace` (`artifacts_repos_log_get.path.namespace`; string, required) — Artifacts namespace name.
  - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$`
- `name` (`artifacts_repos_log_get.path.name`; string, required) — Repository name.
  - pattern: `^[a-zA-Z0-9][a-zA-Z0-9._-]*$`

## Query parameters

- `ref` (`artifacts_repos_log_get.query.ref`; string, optional) — Git ref, branch, tag, or commit hash. Defaults to HEAD.
  - minLength: `1`
- `limit` (`artifacts_repos_log_get.query.limit`; integer, optional)
  - maximum: `1000` · minimum: `1`
- `offset` (`artifacts_repos_log_get.query.offset`; integer, optional)
  - minimum: `0`

## Code samples

### cf CLI

```cf
cf artifacts namespaces repos logs get <name> \
    --namespace <namespace>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/$NAMESPACE/repos/$NAME/log \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Commits.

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
  "result": [
    {
      "author": {
        "email": "string",
        "name": "string"
      },
      "authoredAt": -9007199254740991,
      "committedAt": -9007199254740991,
      "committer": {
        "email": "string",
        "name": "string"
      },
      "hash": "string",
      "message": "string",
      "parents": [
        "string"
      ],
      "treeHash": "string"
    }
  ],
  "result_info": {
    "count": -9007199254740991,
    "cursor": "string",
    "per_page": -9007199254740991
  },
  "success": true
}
```

- `errors` (`artifacts_repos_log_get.response.200.errors`; array of object, required)
  - `code` (`artifacts_repos_log_get.response.200.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_log_get.response.200.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_log_get.response.200.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_log_get.response.200.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_log_get.response.200.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_log_get.response.200.messages`; array of object, required)
  - `code` (`artifacts_repos_log_get.response.200.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_log_get.response.200.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_log_get.response.200.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_log_get.response.200.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_log_get.response.200.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_log_get.response.200.result`; array of object, required)
  - `author` (`artifacts_repos_log_get.response.200.result.author`; object, required)
    - `email` (`artifacts_repos_log_get.response.200.result.author.email`; string, required)
    - `name` (`artifacts_repos_log_get.response.200.result.author.name`; string, required)
  - `authoredAt` (`artifacts_repos_log_get.response.200.result.authoredAt`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `committedAt` (`artifacts_repos_log_get.response.200.result.committedAt`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `committer` (`artifacts_repos_log_get.response.200.result.committer`; object, required)
    - `email` (`artifacts_repos_log_get.response.200.result.committer.email`; string, required)
    - `name` (`artifacts_repos_log_get.response.200.result.committer.name`; string, required)
  - `hash` (`artifacts_repos_log_get.response.200.result.hash`; string, required)
    - pattern: `^[0-9a-f]{40}$`
  - `message` (`artifacts_repos_log_get.response.200.result.message`; string, required)
  - `parents` (`artifacts_repos_log_get.response.200.result.parents`; array of string, required)
    - pattern: `^[0-9a-f]{40}$`
  - `treeHash` (`artifacts_repos_log_get.response.200.result.treeHash`; string, required)
    - pattern: `^[0-9a-f]{40}$`
- `success` (`artifacts_repos_log_get.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`artifacts_repos_log_get.response.200.result_info`; any of, optional)
  - every option has:
    - `count` (`<option>.count`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
    - `per_page` (`<option>.per_page`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - any of the following, each adding:
    - `object` (`artifacts_repos_log_get.response.200.result_info.1`)
      - `cursor` (`artifacts_repos_log_get.response.200.result_info.1.cursor`; string, required)
    - `object` (`artifacts_repos_log_get.response.200.result_info.2`)
      - `page` (`artifacts_repos_log_get.response.200.result_info.2.page`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_count` (`artifacts_repos_log_get.response.200.result_info.2.total_count`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_pages` (`artifacts_repos_log_get.response.200.result_info.2.total_pages`; integer, required)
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

- `errors` (`artifacts_repos_log_get.response.400.errors`; array of object, required)
  - `code` (`artifacts_repos_log_get.response.400.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_log_get.response.400.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_log_get.response.400.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_log_get.response.400.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_log_get.response.400.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_log_get.response.400.messages`; array of object, required)
  - `code` (`artifacts_repos_log_get.response.400.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_log_get.response.400.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_log_get.response.400.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_log_get.response.400.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_log_get.response.400.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_log_get.response.400.result`; object, required, nullable)
- `success` (`artifacts_repos_log_get.response.400.success`; boolean, required)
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

- `errors` (`artifacts_repos_log_get.response.401.errors`; array of object, required)
  - `code` (`artifacts_repos_log_get.response.401.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_log_get.response.401.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_log_get.response.401.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_log_get.response.401.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_log_get.response.401.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_log_get.response.401.messages`; array of object, required)
  - `code` (`artifacts_repos_log_get.response.401.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_log_get.response.401.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_log_get.response.401.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_log_get.response.401.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_log_get.response.401.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_log_get.response.401.result`; object, required, nullable)
- `success` (`artifacts_repos_log_get.response.401.success`; boolean, required)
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

- `errors` (`artifacts_repos_log_get.response.403.errors`; array of object, required)
  - `code` (`artifacts_repos_log_get.response.403.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_log_get.response.403.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_log_get.response.403.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_log_get.response.403.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_log_get.response.403.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_log_get.response.403.messages`; array of object, required)
  - `code` (`artifacts_repos_log_get.response.403.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_log_get.response.403.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_log_get.response.403.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_log_get.response.403.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_log_get.response.403.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_log_get.response.403.result`; object, required, nullable)
- `success` (`artifacts_repos_log_get.response.403.success`; boolean, required)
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

- `errors` (`artifacts_repos_log_get.response.404.errors`; array of object, required)
  - `code` (`artifacts_repos_log_get.response.404.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_log_get.response.404.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_log_get.response.404.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_log_get.response.404.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_log_get.response.404.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_log_get.response.404.messages`; array of object, required)
  - `code` (`artifacts_repos_log_get.response.404.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_log_get.response.404.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_log_get.response.404.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_log_get.response.404.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_log_get.response.404.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_log_get.response.404.result`; object, required, nullable)
- `success` (`artifacts_repos_log_get.response.404.success`; boolean, required)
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

- `errors` (`artifacts_repos_log_get.response.500.errors`; array of object, required)
  - `code` (`artifacts_repos_log_get.response.500.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_log_get.response.500.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_log_get.response.500.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_log_get.response.500.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_log_get.response.500.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_log_get.response.500.messages`; array of object, required)
  - `code` (`artifacts_repos_log_get.response.500.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_log_get.response.500.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_log_get.response.500.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_log_get.response.500.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_log_get.response.500.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_log_get.response.500.result`; object, required, nullable)
- `success` (`artifacts_repos_log_get.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/artifacts/namespaces/repos/logs/methods/get/index.md
