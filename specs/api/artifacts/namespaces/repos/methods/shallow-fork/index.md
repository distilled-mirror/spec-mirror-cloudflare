---
title: "Shallow fork a repository"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Shallow fork a repository

Path: API Reference › Artifacts › Namespaces › Repos

`POST /accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}/shallow-fork`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}/shallow-fork`

Copies the tree of one commit from a source repository in the same account into an existing empty repository as a single parentless commit. Source and target namespaces may have different jurisdictions; copied data is stored in the target namespace’s jurisdiction.

Accepted token permissions (at least one required): `Artifacts Edit`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`artifacts_repos_shallow_fork.path.account_id`; string, required) — Cloudflare account ID.
- `namespace` (`artifacts_repos_shallow_fork.path.namespace`; string, required) — Artifacts namespace name.
  - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$`
- `name` (`artifacts_repos_shallow_fork.path.name`; string, required) — Repository name.
  - pattern: `^[a-zA-Z0-9][a-zA-Z0-9._-]*$`

## Request body

_Required._

- `commit` (`artifacts_repos_shallow_fork.commit`; string, required) — 40-character hexadecimal Git commit hash.
  - pattern: `^[0-9a-fA-F]{40}$`
- `source` (`artifacts_repos_shallow_fork.source`; object, required) — Source repository to copy the commit tree from.
  - `name` (`artifacts_repos_shallow_fork.source.name`; string, required) — Source repository name.
    - maxLength: `256` · pattern: `^[a-zA-Z0-9][a-zA-Z0-9._-]*$`
  - `namespace` (`artifacts_repos_shallow_fork.source.namespace`; string, required) — Source Artifacts namespace name.
    - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$`
- `message` (`artifacts_repos_shallow_fork.message`; string, optional) — Optional commit message for the parentless commit. Must not contain NUL bytes.
  - maxLength: `65536` · minLength: `1`

## Example request

```json
{
  "commit": "string",
  "message": "string",
  "source": {
    "name": "string",
    "namespace": "string"
  }
}
```

## Code samples

### cf CLI

```cf
cf artifacts namespaces repos shallow-fork <name> \
    --namespace <namespace> \
    --commit <commit> \
    --source-name <source-name> \
    --source-namespace <source-namespace>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/$NAMESPACE/repos/$NAME/shallow-fork \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"commit":"<commit>","source":{"name":"<name>","namespace":"<namespace>"}}'
```

## Responses

### 200

Shallow fork already applied.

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
    "head": "string",
    "objects": -9007199254740991,
    "source_commit": "string",
    "tree": "string"
  },
  "result_info": {
    "count": -9007199254740991,
    "cursor": "string",
    "per_page": -9007199254740991
  },
  "success": true
}
```

- `errors` (`artifacts_repos_shallow_fork.response.200.errors`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.200.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.200.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.200.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.200.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.200.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_shallow_fork.response.200.messages`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.200.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.200.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.200.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.200.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.200.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_shallow_fork.response.200.result`; object, required)
  - `head` (`artifacts_repos_shallow_fork.response.200.result.head`; string, required) — 40-character hexadecimal SHA-1 of the new head commit.
    - pattern: `^[0-9a-f]{40}$`
  - `objects` (`artifacts_repos_shallow_fork.response.200.result.objects`; integer, required) — Number of Git objects stored in the target repository.
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `source_commit` (`artifacts_repos_shallow_fork.response.200.result.source_commit`; string, required) — 40-character lowercase hexadecimal SHA-1 of the source commit.
    - pattern: `^[0-9a-f]{40}$`
  - `tree` (`artifacts_repos_shallow_fork.response.200.result.tree`; string, required) — 40-character hexadecimal SHA-1 of the copied root tree.
    - pattern: `^[0-9a-f]{40}$`
- `success` (`artifacts_repos_shallow_fork.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`artifacts_repos_shallow_fork.response.200.result_info`; any of, optional)
  - every option has:
    - `count` (`<option>.count`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
    - `per_page` (`<option>.per_page`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - any of the following, each adding:
    - `object` (`artifacts_repos_shallow_fork.response.200.result_info.1`)
      - `cursor` (`artifacts_repos_shallow_fork.response.200.result_info.1.cursor`; string, required)
    - `object` (`artifacts_repos_shallow_fork.response.200.result_info.2`)
      - `page` (`artifacts_repos_shallow_fork.response.200.result_info.2.page`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_count` (`artifacts_repos_shallow_fork.response.200.result_info.2.total_count`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_pages` (`artifacts_repos_shallow_fork.response.200.result_info.2.total_pages`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`

### 201

Repository shallow forked.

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
    "head": "string",
    "objects": -9007199254740991,
    "source_commit": "string",
    "tree": "string"
  },
  "result_info": {
    "count": -9007199254740991,
    "cursor": "string",
    "per_page": -9007199254740991
  },
  "success": true
}
```

- `errors` (`artifacts_repos_shallow_fork.response.201.errors`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.201.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.201.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.201.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.201.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.201.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_shallow_fork.response.201.messages`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.201.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.201.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.201.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.201.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.201.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_shallow_fork.response.201.result`; object, required)
  - `head` (`artifacts_repos_shallow_fork.response.201.result.head`; string, required) — 40-character hexadecimal SHA-1 of the new head commit.
    - pattern: `^[0-9a-f]{40}$`
  - `objects` (`artifacts_repos_shallow_fork.response.201.result.objects`; integer, required) — Number of Git objects stored in the target repository.
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `source_commit` (`artifacts_repos_shallow_fork.response.201.result.source_commit`; string, required) — 40-character lowercase hexadecimal SHA-1 of the source commit.
    - pattern: `^[0-9a-f]{40}$`
  - `tree` (`artifacts_repos_shallow_fork.response.201.result.tree`; string, required) — 40-character hexadecimal SHA-1 of the copied root tree.
    - pattern: `^[0-9a-f]{40}$`
- `success` (`artifacts_repos_shallow_fork.response.201.success`; boolean, required)
  - one of `true`
- `result_info` (`artifacts_repos_shallow_fork.response.201.result_info`; any of, optional)
  - every option has:
    - `count` (`<option>.count`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
    - `per_page` (`<option>.per_page`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - any of the following, each adding:
    - `object` (`artifacts_repos_shallow_fork.response.201.result_info.1`)
      - `cursor` (`artifacts_repos_shallow_fork.response.201.result_info.1.cursor`; string, required)
    - `object` (`artifacts_repos_shallow_fork.response.201.result_info.2`)
      - `page` (`artifacts_repos_shallow_fork.response.201.result_info.2.page`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_count` (`artifacts_repos_shallow_fork.response.201.result_info.2.total_count`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_pages` (`artifacts_repos_shallow_fork.response.201.result_info.2.total_pages`; integer, required)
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

- `errors` (`artifacts_repos_shallow_fork.response.400.errors`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.400.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.400.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.400.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.400.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.400.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_shallow_fork.response.400.messages`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.400.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.400.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.400.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.400.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.400.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_shallow_fork.response.400.result`; object, required, nullable)
- `success` (`artifacts_repos_shallow_fork.response.400.success`; boolean, required)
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

- `errors` (`artifacts_repos_shallow_fork.response.401.errors`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.401.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.401.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.401.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.401.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.401.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_shallow_fork.response.401.messages`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.401.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.401.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.401.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.401.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.401.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_shallow_fork.response.401.result`; object, required, nullable)
- `success` (`artifacts_repos_shallow_fork.response.401.success`; boolean, required)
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

- `errors` (`artifacts_repos_shallow_fork.response.403.errors`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.403.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.403.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.403.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.403.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.403.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_shallow_fork.response.403.messages`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.403.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.403.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.403.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.403.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.403.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_shallow_fork.response.403.result`; object, required, nullable)
- `success` (`artifacts_repos_shallow_fork.response.403.success`; boolean, required)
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

- `errors` (`artifacts_repos_shallow_fork.response.404.errors`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.404.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.404.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.404.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.404.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.404.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_shallow_fork.response.404.messages`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.404.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.404.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.404.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.404.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.404.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_shallow_fork.response.404.result`; object, required, nullable)
- `success` (`artifacts_repos_shallow_fork.response.404.success`; boolean, required)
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

- `errors` (`artifacts_repos_shallow_fork.response.409.errors`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.409.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.409.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.409.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.409.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.409.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_shallow_fork.response.409.messages`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.409.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.409.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.409.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.409.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.409.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_shallow_fork.response.409.result`; object, required, nullable)
- `success` (`artifacts_repos_shallow_fork.response.409.success`; boolean, required)
  - one of `false`

### 413

Request entity too large.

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

- `errors` (`artifacts_repos_shallow_fork.response.413.errors`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.413.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.413.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.413.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.413.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.413.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_shallow_fork.response.413.messages`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.413.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.413.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.413.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.413.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.413.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_shallow_fork.response.413.result`; object, required, nullable)
- `success` (`artifacts_repos_shallow_fork.response.413.success`; boolean, required)
  - one of `false`

### 422

Unprocessable entity.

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

- `errors` (`artifacts_repos_shallow_fork.response.422.errors`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.422.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.422.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.422.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.422.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.422.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_shallow_fork.response.422.messages`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.422.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.422.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.422.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.422.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.422.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_shallow_fork.response.422.result`; object, required, nullable)
- `success` (`artifacts_repos_shallow_fork.response.422.success`; boolean, required)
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

- `errors` (`artifacts_repos_shallow_fork.response.500.errors`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.500.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.500.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.500.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.500.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.500.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_shallow_fork.response.500.messages`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.500.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.500.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.500.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.500.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.500.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_shallow_fork.response.500.result`; object, required, nullable)
- `success` (`artifacts_repos_shallow_fork.response.500.success`; boolean, required)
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

- `errors` (`artifacts_repos_shallow_fork.response.503.errors`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.503.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.503.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.503.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.503.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.503.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_shallow_fork.response.503.messages`; array of object, required)
  - `code` (`artifacts_repos_shallow_fork.response.503.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_shallow_fork.response.503.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_shallow_fork.response.503.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_shallow_fork.response.503.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_shallow_fork.response.503.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_shallow_fork.response.503.result`; object, required, nullable)
- `success` (`artifacts_repos_shallow_fork.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/artifacts/namespaces/repos/methods/shallow-fork/index.md
