---
title: "List repository refs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List repository refs

Path: API Reference › Artifacts › Namespaces › Repos › Refs

`GET /accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}/refs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}/refs`

Returns HEAD target metadata and a cursor-paginated list of repository refs (branches, tags, and other refs). `peeled_hash` is populated when an annotated tag peels to a commit within peel limits; omitting `peeled_hash` does not imply a tag is lightweight (tags targeting trees/blobs or exceeding peel limits omit it).

Accepted token permissions (at least one required): `Artifacts Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`artifacts_repos_refs_list.path.account_id`; string, required) — Cloudflare account ID.
- `namespace` (`artifacts_repos_refs_list.path.namespace`; string, required) — Artifacts namespace name.
  - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$`
- `name` (`artifacts_repos_refs_list.path.name`; string, required) — Repository name.
  - pattern: `^[a-zA-Z0-9][a-zA-Z0-9._-]*$`

## Query parameters

- `prefix` (`artifacts_repos_refs_list.query.prefix`; string, optional) — Optional ref prefix filter starting with `refs/` (up to 256 UTF-8 bytes), e.g. `refs/heads/` or `refs/tags/`.
  - maxLength: `256` · minLength: `5`
- `limit` (`artifacts_repos_refs_list.query.limit`; integer, optional) — Maximum number of refs to return per page.
  - maximum: `100` · minimum: `1` · default: `100`
- `cursor` (`artifacts_repos_refs_list.query.cursor`; string, optional) — Opaque pagination cursor returned in `result_info.cursor` of the previous page.
  - maxLength: `16384` · minLength: `1`

## Code samples

### cf CLI

```cf
cf artifacts namespaces repos refs list \
    --namespace <namespace> \
    --name <name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/$NAMESPACE/repos/$NAME/refs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Repository HEAD target and ref entries.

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
    "head": {
      "hash": "string",
      "target": "string"
    },
    "refs": [
      {
        "hash": "string",
        "kind": "branch",
        "name": "string",
        "peeled_hash": "string",
        "short_name": "string"
      }
    ]
  },
  "result_info": {
    "count": -9007199254740991,
    "cursor": "string",
    "per_page": -9007199254740991
  },
  "success": true
}
```

- `errors` (`artifacts_repos_refs_list.response.200.errors`; array of object, required)
  - `code` (`artifacts_repos_refs_list.response.200.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_refs_list.response.200.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_refs_list.response.200.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_refs_list.response.200.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_refs_list.response.200.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_refs_list.response.200.messages`; array of object, required)
  - `code` (`artifacts_repos_refs_list.response.200.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_refs_list.response.200.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_refs_list.response.200.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_refs_list.response.200.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_refs_list.response.200.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_refs_list.response.200.result`; object, required)
  - `head` (`artifacts_repos_refs_list.response.200.result.head`; object, required) — Repository symbolic HEAD target and stored object hash.
    - `hash` (`artifacts_repos_refs_list.response.200.result.head.hash`; string, required, nullable) — Stored object SHA-1 without tag peeling, or null when the HEAD target does not exist.
      - pattern: `^[0-9a-f]{40}$`
    - `target` (`artifacts_repos_refs_list.response.200.result.head.target`; string, required) — Full symbolic HEAD target ref name, e.g. refs/heads/main.
  - `refs` (`artifacts_repos_refs_list.response.200.result.refs`; array of object, required) — Page of repository refs in ascending UTF-8 code-point order.
    - `hash` (`artifacts_repos_refs_list.response.200.result.refs.hash`; string, required) — 40-character lowercase SHA-1 object hash stored by the ref.
      - pattern: `^[0-9a-f]{40}$`
    - `kind` (`artifacts_repos_refs_list.response.200.result.refs.kind`; string, required) — Coarse Git ref classification.
      - one of `"branch"`, `"tag"`, `"other"`
    - `name` (`artifacts_repos_refs_list.response.200.result.refs.name`; string, required) — Full Git ref name, e.g. refs/heads/main or refs/tags/v1.0.0.
    - `short_name` (`artifacts_repos_refs_list.response.200.result.refs.short_name`; string, required) — Display ref name with refs/heads/ or refs/tags/ stripped; equals name otherwise.
    - `peeled_hash` (`artifacts_repos_refs_list.response.200.result.refs.peeled_hash`; string, optional) — 40-character lowercase SHA-1 of the target commit when an annotated tag peels to a commit within peel limits; omitted for lightweight tags, tags targeting non-commit objects (trees or blobs), or unpeelable tags.
      - pattern: `^[0-9a-f]{40}$`
- `success` (`artifacts_repos_refs_list.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`artifacts_repos_refs_list.response.200.result_info`; object, optional)
  - `count` (`artifacts_repos_refs_list.response.200.result_info.count`; integer, required) — Number of entries returned on this page.
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `per_page` (`artifacts_repos_refs_list.response.200.result_info.per_page`; integer, required) — Requested maximum number of entries per page.
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `cursor` (`artifacts_repos_refs_list.response.200.result_info.cursor`; string, optional) — Opaque pagination cursor for the next page; omitted on the final page.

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

- `errors` (`artifacts_repos_refs_list.response.400.errors`; array of object, required)
  - `code` (`artifacts_repos_refs_list.response.400.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_refs_list.response.400.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_refs_list.response.400.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_refs_list.response.400.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_refs_list.response.400.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_refs_list.response.400.messages`; array of object, required)
  - `code` (`artifacts_repos_refs_list.response.400.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_refs_list.response.400.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_refs_list.response.400.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_refs_list.response.400.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_refs_list.response.400.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_refs_list.response.400.result`; object, required, nullable)
- `success` (`artifacts_repos_refs_list.response.400.success`; boolean, required)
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

- `errors` (`artifacts_repos_refs_list.response.401.errors`; array of object, required)
  - `code` (`artifacts_repos_refs_list.response.401.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_refs_list.response.401.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_refs_list.response.401.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_refs_list.response.401.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_refs_list.response.401.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_refs_list.response.401.messages`; array of object, required)
  - `code` (`artifacts_repos_refs_list.response.401.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_refs_list.response.401.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_refs_list.response.401.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_refs_list.response.401.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_refs_list.response.401.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_refs_list.response.401.result`; object, required, nullable)
- `success` (`artifacts_repos_refs_list.response.401.success`; boolean, required)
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

- `errors` (`artifacts_repos_refs_list.response.403.errors`; array of object, required)
  - `code` (`artifacts_repos_refs_list.response.403.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_refs_list.response.403.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_refs_list.response.403.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_refs_list.response.403.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_refs_list.response.403.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_refs_list.response.403.messages`; array of object, required)
  - `code` (`artifacts_repos_refs_list.response.403.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_refs_list.response.403.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_refs_list.response.403.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_refs_list.response.403.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_refs_list.response.403.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_refs_list.response.403.result`; object, required, nullable)
- `success` (`artifacts_repos_refs_list.response.403.success`; boolean, required)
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

- `errors` (`artifacts_repos_refs_list.response.404.errors`; array of object, required)
  - `code` (`artifacts_repos_refs_list.response.404.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_refs_list.response.404.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_refs_list.response.404.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_refs_list.response.404.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_refs_list.response.404.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_refs_list.response.404.messages`; array of object, required)
  - `code` (`artifacts_repos_refs_list.response.404.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_refs_list.response.404.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_refs_list.response.404.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_refs_list.response.404.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_refs_list.response.404.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_refs_list.response.404.result`; object, required, nullable)
- `success` (`artifacts_repos_refs_list.response.404.success`; boolean, required)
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

- `errors` (`artifacts_repos_refs_list.response.500.errors`; array of object, required)
  - `code` (`artifacts_repos_refs_list.response.500.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_refs_list.response.500.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_refs_list.response.500.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_refs_list.response.500.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_refs_list.response.500.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_refs_list.response.500.messages`; array of object, required)
  - `code` (`artifacts_repos_refs_list.response.500.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_refs_list.response.500.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_refs_list.response.500.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_refs_list.response.500.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_refs_list.response.500.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_refs_list.response.500.result`; object, required, nullable)
- `success` (`artifacts_repos_refs_list.response.500.success`; boolean, required)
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

- `errors` (`artifacts_repos_refs_list.response.503.errors`; array of object, required)
  - `code` (`artifacts_repos_refs_list.response.503.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_refs_list.response.503.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_refs_list.response.503.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_refs_list.response.503.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_refs_list.response.503.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_refs_list.response.503.messages`; array of object, required)
  - `code` (`artifacts_repos_refs_list.response.503.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_refs_list.response.503.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_refs_list.response.503.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_refs_list.response.503.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_refs_list.response.503.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_refs_list.response.503.result`; object, required, nullable)
- `success` (`artifacts_repos_refs_list.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/artifacts/namespaces/repos/refs/methods/list/index.md
