---
title: "List a Git tree by ref and path"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List a Git tree by ref and path

Path: API Reference › Artifacts › Namespaces › Repos › Trees

`GET /accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}/tree`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}/tree`

Returns decoded entries for a tree resolved by optional ref (defaults to HEAD) and optional directory path. Supports recursive expansion (`?recursive=true`) and cursor pagination (capped at 1000 entries per page, depth 64).

Accepted token permissions (at least one required): `Artifacts Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`artifacts_repos_tree_list.path.account_id`; string, required) — Cloudflare account ID.
- `namespace` (`artifacts_repos_tree_list.path.namespace`; string, required) — Artifacts namespace name.
  - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$`
- `name` (`artifacts_repos_tree_list.path.name`; string, required) — Repository name.
  - pattern: `^[a-zA-Z0-9][a-zA-Z0-9._-]*$`

## Query parameters

- `ref` (`artifacts_repos_tree_list.query.ref`; string, optional) — Git ref, branch, tag, or commit hash. Defaults to HEAD.
  - minLength: `1`
- `path` (`artifacts_repos_tree_list.query.path`; string, optional) — Optional directory path relative to the repository root.
- `recursive` (`artifacts_repos_tree_list.query.recursive`; string, optional) — When true, recursively expands subdirectories up to max_depth.
  - one of `"true"`, `"false"`, `"1"`, `"0"`
- `limit` (`artifacts_repos_tree_list.query.limit`; integer, optional) — Maximum number of entries returned per page (1–1000, default 1000).
  - maximum: `1000` · minimum: `1` · default: `1000`
- `max_depth` (`artifacts_repos_tree_list.query.max_depth`; integer, optional) — Maximum directory depth when recursive=true (1–64, default 64).
  - maximum: `64` · minimum: `1` · default: `64`
- `cursor` (`artifacts_repos_tree_list.query.cursor`; string, optional) — Opaque cursor from the previous page’s `result_info.cursor`. Repeat the original `ref`, `path`, `recursive`, and `max_depth` or the request returns 400. An omitted ref and `HEAD` are equivalent. Pagination stays on the original tree snapshot even if the branch moves.
  - maxLength: `8192` · minLength: `1`

## Code samples

### cf CLI

```cf
cf artifacts namespaces repos trees list \
    --namespace <namespace> \
    --name <name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/$NAMESPACE/repos/$NAME/tree \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Resolved tree listing.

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
    "entries": [
      {
        "hash": "string",
        "mode": "string",
        "name": "string",
        "path": "string",
        "size": 9007199254740991,
        "type": "tree"
      }
    ],
    "incomplete": true,
    "path": "string",
    "tree_hash": "string",
    "truncated": true
  },
  "result_info": {
    "count": -9007199254740991,
    "cursor": "string",
    "per_page": -9007199254740991
  },
  "success": true
}
```

Headers:

- `cache-control` (`artifacts_repos_tree_list.response.200.header.cache-control`; string, optional)

Body:

- `errors` (`artifacts_repos_tree_list.response.200.errors`; array of object, required)
  - `code` (`artifacts_repos_tree_list.response.200.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_list.response.200.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_list.response.200.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_list.response.200.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_list.response.200.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_tree_list.response.200.messages`; array of object, required)
  - `code` (`artifacts_repos_tree_list.response.200.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_list.response.200.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_list.response.200.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_list.response.200.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_list.response.200.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_tree_list.response.200.result`; object, required)
  - `entries` (`artifacts_repos_tree_list.response.200.result.entries`; array of object, required) — Entries under the resolved tree for this page.
    - `hash` (`artifacts_repos_tree_list.response.200.result.entries.hash`; string, required)
      - pattern: `^[0-9a-f]{40}$`
    - `mode` (`artifacts_repos_tree_list.response.200.result.entries.mode`; string, required)
    - `name` (`artifacts_repos_tree_list.response.200.result.entries.name`; string, required)
    - `path` (`artifacts_repos_tree_list.response.200.result.entries.path`; string, required) — Path relative to the resolved directory (equals name at the top level).
    - `type` (`artifacts_repos_tree_list.response.200.result.entries.type`; string, required)
      - one of `"tree"`, `"blob"`, `"symlink"`, `"gitlink"`, `"exec"`
    - `size` (`artifacts_repos_tree_list.response.200.result.entries.size`; integer, optional) — Uncompressed blob byte size when available without full decompression; omitted for trees, gitlinks, loose blobs, and entries beyond the per-request size lookup cap.
      - maximum: `9007199254740991` · minimum: `0`
  - `path` (`artifacts_repos_tree_list.response.200.result.path`; string, required) — Normalized directory path relative to the repository root (empty string for root).
  - `tree_hash` (`artifacts_repos_tree_list.response.200.result.tree_hash`; string, required) — 40-character lowercase SHA-1 hash of the resolved tree object.
    - pattern: `^[0-9a-f]{40}$`
  - `truncated` (`artifacts_repos_tree_list.response.200.result.truncated`; boolean, required) — True when more entries remain (see result_info.cursor) or recursive traversal stopped at max_depth.
  - `incomplete` (`artifacts_repos_tree_list.response.200.result.incomplete`; boolean, optional) — Present and true when this page hit a backfill cutoff, skipped a missing subtree, or omitted optional blob sizes (such as loose blobs or entries beyond the per-request size lookup cap). Because missing subtrees and loose-blob size omissions are persistent, callers should not retry automatically in a loop.
- `success` (`artifacts_repos_tree_list.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`artifacts_repos_tree_list.response.200.result_info`; object, optional)
  - `count` (`artifacts_repos_tree_list.response.200.result_info.count`; integer, required) — Number of entries returned on this page.
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `per_page` (`artifacts_repos_tree_list.response.200.result_info.per_page`; integer, required) — Requested maximum number of entries per page.
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `cursor` (`artifacts_repos_tree_list.response.200.result_info.cursor`; string, optional) — Opaque pagination cursor for the next page; omitted on the final page.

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

- `errors` (`artifacts_repos_tree_list.response.400.errors`; array of object, required)
  - `code` (`artifacts_repos_tree_list.response.400.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_list.response.400.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_list.response.400.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_list.response.400.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_list.response.400.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_tree_list.response.400.messages`; array of object, required)
  - `code` (`artifacts_repos_tree_list.response.400.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_list.response.400.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_list.response.400.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_list.response.400.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_list.response.400.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_tree_list.response.400.result`; object, required, nullable)
- `success` (`artifacts_repos_tree_list.response.400.success`; boolean, required)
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

- `errors` (`artifacts_repos_tree_list.response.401.errors`; array of object, required)
  - `code` (`artifacts_repos_tree_list.response.401.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_list.response.401.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_list.response.401.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_list.response.401.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_list.response.401.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_tree_list.response.401.messages`; array of object, required)
  - `code` (`artifacts_repos_tree_list.response.401.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_list.response.401.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_list.response.401.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_list.response.401.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_list.response.401.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_tree_list.response.401.result`; object, required, nullable)
- `success` (`artifacts_repos_tree_list.response.401.success`; boolean, required)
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

- `errors` (`artifacts_repos_tree_list.response.403.errors`; array of object, required)
  - `code` (`artifacts_repos_tree_list.response.403.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_list.response.403.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_list.response.403.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_list.response.403.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_list.response.403.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_tree_list.response.403.messages`; array of object, required)
  - `code` (`artifacts_repos_tree_list.response.403.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_list.response.403.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_list.response.403.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_list.response.403.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_list.response.403.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_tree_list.response.403.result`; object, required, nullable)
- `success` (`artifacts_repos_tree_list.response.403.success`; boolean, required)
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

- `errors` (`artifacts_repos_tree_list.response.404.errors`; array of object, required)
  - `code` (`artifacts_repos_tree_list.response.404.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_list.response.404.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_list.response.404.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_list.response.404.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_list.response.404.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_tree_list.response.404.messages`; array of object, required)
  - `code` (`artifacts_repos_tree_list.response.404.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_list.response.404.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_list.response.404.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_list.response.404.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_list.response.404.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_tree_list.response.404.result`; object, required, nullable)
- `success` (`artifacts_repos_tree_list.response.404.success`; boolean, required)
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

- `errors` (`artifacts_repos_tree_list.response.500.errors`; array of object, required)
  - `code` (`artifacts_repos_tree_list.response.500.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_list.response.500.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_list.response.500.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_list.response.500.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_list.response.500.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_tree_list.response.500.messages`; array of object, required)
  - `code` (`artifacts_repos_tree_list.response.500.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_list.response.500.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_list.response.500.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_list.response.500.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_list.response.500.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_tree_list.response.500.result`; object, required, nullable)
- `success` (`artifacts_repos_tree_list.response.500.success`; boolean, required)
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

- `errors` (`artifacts_repos_tree_list.response.503.errors`; array of object, required)
  - `code` (`artifacts_repos_tree_list.response.503.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_list.response.503.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_list.response.503.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_list.response.503.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_list.response.503.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_tree_list.response.503.messages`; array of object, required)
  - `code` (`artifacts_repos_tree_list.response.503.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_tree_list.response.503.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_tree_list.response.503.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_tree_list.response.503.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_tree_list.response.503.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_tree_list.response.503.result`; object, required, nullable)
- `success` (`artifacts_repos_tree_list.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/artifacts/namespaces/repos/trees/methods/list/index.md
