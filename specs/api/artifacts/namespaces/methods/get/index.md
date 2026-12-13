---
title: "Get a namespace"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a namespace

Path: API Reference › Artifacts › Namespaces

`GET /accounts/{account_id}/artifacts/namespaces/{namespace}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/artifacts/namespaces/{namespace}`

Returns an Artifacts namespace summary.

Accepted token permissions (at least one required): `Artifacts Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`artifacts_namespaces_get.path.account_id`; string, required) — Cloudflare account ID.
- `namespace` (`artifacts_namespaces_get.path.namespace`; string, required) — Artifacts namespace name.
  - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$`

## Code samples

### cf CLI

```cf
cf artifacts namespaces get <namespace>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/$NAMESPACE \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Namespace.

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
    "jurisdiction": "unrestricted",
    "namespace": "string",
    "repo_count": -9007199254740991,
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

- `errors` (`artifacts_namespaces_get.response.200.errors`; array of object, required)
  - `code` (`artifacts_namespaces_get.response.200.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_namespaces_get.response.200.errors.message`; string, required)
  - `documentation_url` (`artifacts_namespaces_get.response.200.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_namespaces_get.response.200.errors.source`; object, optional)
    - `pointer` (`artifacts_namespaces_get.response.200.errors.source.pointer`; string, optional)
- `messages` (`artifacts_namespaces_get.response.200.messages`; array of object, required)
  - `code` (`artifacts_namespaces_get.response.200.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_namespaces_get.response.200.messages.message`; string, required)
  - `documentation_url` (`artifacts_namespaces_get.response.200.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_namespaces_get.response.200.messages.source`; object, optional)
    - `pointer` (`artifacts_namespaces_get.response.200.messages.source.pointer`; string, optional)
- `result` (`artifacts_namespaces_get.response.200.result`; object, required)
  - `created_at` (`artifacts_namespaces_get.response.200.result.created_at`; string, required)
    - format: `date-time` · pattern: `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`
  - `jurisdiction` (`artifacts_namespaces_get.response.200.result.jurisdiction`; string, required)
    - one of `"unrestricted"`, `"us"`, `"eu"`, `"fedramp"`
  - `namespace` (`artifacts_namespaces_get.response.200.result.namespace`; string, required)
  - `repo_count` (`artifacts_namespaces_get.response.200.result.repo_count`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `updated_at` (`artifacts_namespaces_get.response.200.result.updated_at`; string, required)
    - format: `date-time` · pattern: `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`
- `success` (`artifacts_namespaces_get.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`artifacts_namespaces_get.response.200.result_info`; any of, optional)
  - every option has:
    - `count` (`<option>.count`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
    - `per_page` (`<option>.per_page`; integer, required)
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - any of the following, each adding:
    - `object` (`artifacts_namespaces_get.response.200.result_info.1`)
      - `cursor` (`artifacts_namespaces_get.response.200.result_info.1.cursor`; string, required)
    - `object` (`artifacts_namespaces_get.response.200.result_info.2`)
      - `page` (`artifacts_namespaces_get.response.200.result_info.2.page`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_count` (`artifacts_namespaces_get.response.200.result_info.2.total_count`; integer, required)
        - maximum: `9007199254740991` · minimum: `-9007199254740991`
      - `total_pages` (`artifacts_namespaces_get.response.200.result_info.2.total_pages`; integer, required)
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

- `errors` (`artifacts_namespaces_get.response.400.errors`; array of object, required)
  - `code` (`artifacts_namespaces_get.response.400.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_namespaces_get.response.400.errors.message`; string, required)
  - `documentation_url` (`artifacts_namespaces_get.response.400.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_namespaces_get.response.400.errors.source`; object, optional)
    - `pointer` (`artifacts_namespaces_get.response.400.errors.source.pointer`; string, optional)
- `messages` (`artifacts_namespaces_get.response.400.messages`; array of object, required)
  - `code` (`artifacts_namespaces_get.response.400.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_namespaces_get.response.400.messages.message`; string, required)
  - `documentation_url` (`artifacts_namespaces_get.response.400.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_namespaces_get.response.400.messages.source`; object, optional)
    - `pointer` (`artifacts_namespaces_get.response.400.messages.source.pointer`; string, optional)
- `result` (`artifacts_namespaces_get.response.400.result`; object, required, nullable)
- `success` (`artifacts_namespaces_get.response.400.success`; boolean, required)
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

- `errors` (`artifacts_namespaces_get.response.401.errors`; array of object, required)
  - `code` (`artifacts_namespaces_get.response.401.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_namespaces_get.response.401.errors.message`; string, required)
  - `documentation_url` (`artifacts_namespaces_get.response.401.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_namespaces_get.response.401.errors.source`; object, optional)
    - `pointer` (`artifacts_namespaces_get.response.401.errors.source.pointer`; string, optional)
- `messages` (`artifacts_namespaces_get.response.401.messages`; array of object, required)
  - `code` (`artifacts_namespaces_get.response.401.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_namespaces_get.response.401.messages.message`; string, required)
  - `documentation_url` (`artifacts_namespaces_get.response.401.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_namespaces_get.response.401.messages.source`; object, optional)
    - `pointer` (`artifacts_namespaces_get.response.401.messages.source.pointer`; string, optional)
- `result` (`artifacts_namespaces_get.response.401.result`; object, required, nullable)
- `success` (`artifacts_namespaces_get.response.401.success`; boolean, required)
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

- `errors` (`artifacts_namespaces_get.response.403.errors`; array of object, required)
  - `code` (`artifacts_namespaces_get.response.403.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_namespaces_get.response.403.errors.message`; string, required)
  - `documentation_url` (`artifacts_namespaces_get.response.403.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_namespaces_get.response.403.errors.source`; object, optional)
    - `pointer` (`artifacts_namespaces_get.response.403.errors.source.pointer`; string, optional)
- `messages` (`artifacts_namespaces_get.response.403.messages`; array of object, required)
  - `code` (`artifacts_namespaces_get.response.403.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_namespaces_get.response.403.messages.message`; string, required)
  - `documentation_url` (`artifacts_namespaces_get.response.403.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_namespaces_get.response.403.messages.source`; object, optional)
    - `pointer` (`artifacts_namespaces_get.response.403.messages.source.pointer`; string, optional)
- `result` (`artifacts_namespaces_get.response.403.result`; object, required, nullable)
- `success` (`artifacts_namespaces_get.response.403.success`; boolean, required)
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

- `errors` (`artifacts_namespaces_get.response.404.errors`; array of object, required)
  - `code` (`artifacts_namespaces_get.response.404.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_namespaces_get.response.404.errors.message`; string, required)
  - `documentation_url` (`artifacts_namespaces_get.response.404.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_namespaces_get.response.404.errors.source`; object, optional)
    - `pointer` (`artifacts_namespaces_get.response.404.errors.source.pointer`; string, optional)
- `messages` (`artifacts_namespaces_get.response.404.messages`; array of object, required)
  - `code` (`artifacts_namespaces_get.response.404.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_namespaces_get.response.404.messages.message`; string, required)
  - `documentation_url` (`artifacts_namespaces_get.response.404.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_namespaces_get.response.404.messages.source`; object, optional)
    - `pointer` (`artifacts_namespaces_get.response.404.messages.source.pointer`; string, optional)
- `result` (`artifacts_namespaces_get.response.404.result`; object, required, nullable)
- `success` (`artifacts_namespaces_get.response.404.success`; boolean, required)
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

- `errors` (`artifacts_namespaces_get.response.500.errors`; array of object, required)
  - `code` (`artifacts_namespaces_get.response.500.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_namespaces_get.response.500.errors.message`; string, required)
  - `documentation_url` (`artifacts_namespaces_get.response.500.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_namespaces_get.response.500.errors.source`; object, optional)
    - `pointer` (`artifacts_namespaces_get.response.500.errors.source.pointer`; string, optional)
- `messages` (`artifacts_namespaces_get.response.500.messages`; array of object, required)
  - `code` (`artifacts_namespaces_get.response.500.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_namespaces_get.response.500.messages.message`; string, required)
  - `documentation_url` (`artifacts_namespaces_get.response.500.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_namespaces_get.response.500.messages.source`; object, optional)
    - `pointer` (`artifacts_namespaces_get.response.500.messages.source.pointer`; string, optional)
- `result` (`artifacts_namespaces_get.response.500.result`; object, required, nullable)
- `success` (`artifacts_namespaces_get.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/artifacts/namespaces/methods/get/index.md
