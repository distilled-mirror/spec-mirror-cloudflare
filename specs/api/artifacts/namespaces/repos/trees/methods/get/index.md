---
title: "Read a Git tree"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Read a Git tree

Path: API Reference › Artifacts › Namespaces › Repos › Trees

`GET /accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}/tree/{hash}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}/tree/{hash}`

Returns decoded entries for an immutable Git tree object. A commit hash returns that commit's root tree; a blob or tag hash returns 422. Tree responses are cacheable forever by hash.

Accepted token permissions (at least one required): `Artifacts Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`artifacts_repos_tree_get.path.account_id`; string, required) — Cloudflare account ID.
- `namespace` (`artifacts_repos_tree_get.path.namespace`; string, required) — Artifacts namespace name.
  - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$`
- `name` (`artifacts_repos_tree_get.path.name`; string, required) — Repository name.
  - pattern: `^[a-zA-Z0-9][a-zA-Z0-9._-]*$`
- `hash` (`artifacts_repos_tree_get.path.hash`; string, required) — 40-character lowercase hexadecimal Git object hash.
  - pattern: `^[0-9a-f]{40}$`

## Code samples

### cf CLI

```cf
cf artifacts namespaces repos trees get <hash> \
    --namespace <namespace> \
    --name <name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/$NAMESPACE/repos/$NAME/tree/$HASH \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Tree entries.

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
      "hash": "string",
      "mode": "string",
      "name": "string",
      "size": 9007199254740991,
      "type": "tree"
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

Headers:

- `cache-control` (`artifacts_repos_tree_get.response.200.header.cache-control`; string, optional)

Body:

- `errors` (`artifacts_repos_tree_get.response.200.errors`; array of object, required)
  - `code` (`artifacts_repos_tree_get.response.200.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_get.response.200.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_get.response.200.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_get.response.200.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_get.response.200.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_tree_get.response.200.messages`; array of object, required)
  - `code` (`artifacts_repos_tree_get.response.200.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_get.response.200.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_get.response.200.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_get.response.200.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_get.response.200.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_tree_get.response.200.result`; array of object, required)
  - `hash` (`artifacts_repos_tree_get.response.200.result.hash`; string, required)
    - pattern: `^[0-9a-f]{40}$`
  - `mode` (`artifacts_repos_tree_get.response.200.result.mode`; string, required)
  - `name` (`artifacts_repos_tree_get.response.200.result.name`; string, required)
  - `type` (`artifacts_repos_tree_get.response.200.result.type`; string, required)
    - one of `"tree"`, `"blob"`, `"symlink"`, `"gitlink"`, `"exec"`
  - `size` (`artifacts_repos_tree_get.response.200.result.size`; integer, optional) — Uncompressed blob byte size when available without full decompression; omitted for trees, gitlinks, loose blobs, and entries beyond the per-request size lookup cap.
    - maximum: `9007199254740991` · minimum: `0`
- `success` (`artifacts_repos_tree_get.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`artifacts_repos_tree_get.response.200.result_info`; any of, optional)
  - every option has:
    - `count` (`<option>.count`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
    - `per_page` (`<option>.per_page`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - any of the following, each adding:
    - `object` (`artifacts_repos_tree_get.response.200.result_info.1`)
      - `cursor` (`artifacts_repos_tree_get.response.200.result_info.1.cursor`; string, required)
    - `object` (`artifacts_repos_tree_get.response.200.result_info.2`)
      - `page` (`artifacts_repos_tree_get.response.200.result_info.2.page`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_count` (`artifacts_repos_tree_get.response.200.result_info.2.total_count`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_pages` (`artifacts_repos_tree_get.response.200.result_info.2.total_pages`; integer, required)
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

- `errors` (`artifacts_repos_tree_get.response.400.errors`; array of object, required)
  - `code` (`artifacts_repos_tree_get.response.400.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_get.response.400.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_get.response.400.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_get.response.400.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_get.response.400.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_tree_get.response.400.messages`; array of object, required)
  - `code` (`artifacts_repos_tree_get.response.400.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_get.response.400.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_get.response.400.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_get.response.400.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_get.response.400.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_tree_get.response.400.result`; object, required, nullable)
- `success` (`artifacts_repos_tree_get.response.400.success`; boolean, required)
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

- `errors` (`artifacts_repos_tree_get.response.401.errors`; array of object, required)
  - `code` (`artifacts_repos_tree_get.response.401.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_get.response.401.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_get.response.401.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_get.response.401.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_get.response.401.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_tree_get.response.401.messages`; array of object, required)
  - `code` (`artifacts_repos_tree_get.response.401.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_get.response.401.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_get.response.401.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_get.response.401.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_get.response.401.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_tree_get.response.401.result`; object, required, nullable)
- `success` (`artifacts_repos_tree_get.response.401.success`; boolean, required)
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

- `errors` (`artifacts_repos_tree_get.response.403.errors`; array of object, required)
  - `code` (`artifacts_repos_tree_get.response.403.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_get.response.403.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_get.response.403.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_get.response.403.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_get.response.403.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_tree_get.response.403.messages`; array of object, required)
  - `code` (`artifacts_repos_tree_get.response.403.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_get.response.403.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_get.response.403.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_get.response.403.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_get.response.403.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_tree_get.response.403.result`; object, required, nullable)
- `success` (`artifacts_repos_tree_get.response.403.success`; boolean, required)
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

- `errors` (`artifacts_repos_tree_get.response.404.errors`; array of object, required)
  - `code` (`artifacts_repos_tree_get.response.404.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_get.response.404.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_get.response.404.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_get.response.404.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_get.response.404.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_tree_get.response.404.messages`; array of object, required)
  - `code` (`artifacts_repos_tree_get.response.404.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_get.response.404.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_get.response.404.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_get.response.404.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_get.response.404.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_tree_get.response.404.result`; object, required, nullable)
- `success` (`artifacts_repos_tree_get.response.404.success`; boolean, required)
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

- `errors` (`artifacts_repos_tree_get.response.422.errors`; array of object, required)
  - `code` (`artifacts_repos_tree_get.response.422.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_get.response.422.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_get.response.422.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_get.response.422.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_get.response.422.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_tree_get.response.422.messages`; array of object, required)
  - `code` (`artifacts_repos_tree_get.response.422.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_get.response.422.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_get.response.422.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_get.response.422.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_get.response.422.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_tree_get.response.422.result`; object, required, nullable)
- `success` (`artifacts_repos_tree_get.response.422.success`; boolean, required)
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

- `errors` (`artifacts_repos_tree_get.response.500.errors`; array of object, required)
  - `code` (`artifacts_repos_tree_get.response.500.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_get.response.500.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_get.response.500.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_get.response.500.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_get.response.500.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_tree_get.response.500.messages`; array of object, required)
  - `code` (`artifacts_repos_tree_get.response.500.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_get.response.500.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_get.response.500.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_get.response.500.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_get.response.500.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_tree_get.response.500.result`; object, required, nullable)
- `success` (`artifacts_repos_tree_get.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/artifacts/namespaces/repos/trees/methods/get/index.md
