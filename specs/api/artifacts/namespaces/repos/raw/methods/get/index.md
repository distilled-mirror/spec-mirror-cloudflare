---
title: "Read a raw file with content type"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Read a raw file with content type

Path: API Reference › Artifacts › Namespaces › Repos › Raw

`GET /accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}/raw/{ref}/{path}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/artifacts/namespaces/{namespace}/repos/{name}/raw/{ref}/{path}`

Returns file bytes resolved by ref and path, with a sniffed content type and browser-safe response headers.

Accepted token permissions (at least one required): `Artifacts Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`artifacts_repos_raw_get.path.account_id`; string, required) — Cloudflare account ID.
- `namespace` (`artifacts_repos_raw_get.path.namespace`; string, required) — Artifacts namespace name.
  - maxLength: `63` · minLength: `2` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9._-]*[a-zA-Z0-9._])?$`
- `name` (`artifacts_repos_raw_get.path.name`; string, required) — Repository name.
  - pattern: `^[a-zA-Z0-9][a-zA-Z0-9._-]*$`
- `ref` (`artifacts_repos_raw_get.path.ref`; string, required) — Git ref, branch, tag, or 40-character commit hash.
  - minLength: `1`
- `path` (`artifacts_repos_raw_get.path.path`; string, required) — File path. May contain slashes.
  - minLength: `1`

## Code samples

### cf CLI

```cf
cf artifacts namespaces repos raw get <path> \
    --namespace <namespace> \
    --name <name> \
    --ref <ref>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/$NAMESPACE/repos/$NAME/raw/$REF/$PATH \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

File bytes with sniffed Content-Type and browser-safe response headers.

Headers:

- `content-length` (`artifacts_repos_raw_get.response.200.header.content-length`; integer, optional) — Size of the response body in bytes.
- `content-security-policy` (`artifacts_repos_raw_get.response.200.header.content-security-policy`; string, optional)

#### Body (application/json)

Type: `string`

##### Example

```json
"string"
```

#### Body (text/html)

Type: `string`

##### Example

```text
string
```

#### Body (text/plain)

Type: `string`

##### Example

```text
string
```

#### Body (application/octet-stream)

Type: `string`

- format: `binary`

##### Example

```text
string
```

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

- `errors` (`artifacts_repos_raw_get.response.400.errors`; array of object, required)
  - `code` (`artifacts_repos_raw_get.response.400.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_raw_get.response.400.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_raw_get.response.400.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_raw_get.response.400.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_raw_get.response.400.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_raw_get.response.400.messages`; array of object, required)
  - `code` (`artifacts_repos_raw_get.response.400.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_raw_get.response.400.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_raw_get.response.400.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_raw_get.response.400.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_raw_get.response.400.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_raw_get.response.400.result`; object, required, nullable)
- `success` (`artifacts_repos_raw_get.response.400.success`; boolean, required)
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

- `errors` (`artifacts_repos_raw_get.response.401.errors`; array of object, required)
  - `code` (`artifacts_repos_raw_get.response.401.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_raw_get.response.401.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_raw_get.response.401.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_raw_get.response.401.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_raw_get.response.401.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_raw_get.response.401.messages`; array of object, required)
  - `code` (`artifacts_repos_raw_get.response.401.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_raw_get.response.401.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_raw_get.response.401.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_raw_get.response.401.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_raw_get.response.401.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_raw_get.response.401.result`; object, required, nullable)
- `success` (`artifacts_repos_raw_get.response.401.success`; boolean, required)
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

- `errors` (`artifacts_repos_raw_get.response.403.errors`; array of object, required)
  - `code` (`artifacts_repos_raw_get.response.403.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_raw_get.response.403.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_raw_get.response.403.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_raw_get.response.403.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_raw_get.response.403.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_raw_get.response.403.messages`; array of object, required)
  - `code` (`artifacts_repos_raw_get.response.403.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_raw_get.response.403.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_raw_get.response.403.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_raw_get.response.403.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_raw_get.response.403.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_raw_get.response.403.result`; object, required, nullable)
- `success` (`artifacts_repos_raw_get.response.403.success`; boolean, required)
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

- `errors` (`artifacts_repos_raw_get.response.404.errors`; array of object, required)
  - `code` (`artifacts_repos_raw_get.response.404.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_raw_get.response.404.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_raw_get.response.404.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_raw_get.response.404.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_raw_get.response.404.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_raw_get.response.404.messages`; array of object, required)
  - `code` (`artifacts_repos_raw_get.response.404.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_raw_get.response.404.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_raw_get.response.404.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_raw_get.response.404.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_raw_get.response.404.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_raw_get.response.404.result`; object, required, nullable)
- `success` (`artifacts_repos_raw_get.response.404.success`; boolean, required)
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

- `errors` (`artifacts_repos_raw_get.response.413.errors`; array of object, required)
  - `code` (`artifacts_repos_raw_get.response.413.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_raw_get.response.413.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_raw_get.response.413.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_raw_get.response.413.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_raw_get.response.413.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_raw_get.response.413.messages`; array of object, required)
  - `code` (`artifacts_repos_raw_get.response.413.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_raw_get.response.413.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_raw_get.response.413.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_raw_get.response.413.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_raw_get.response.413.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_raw_get.response.413.result`; object, required, nullable)
- `success` (`artifacts_repos_raw_get.response.413.success`; boolean, required)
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

- `errors` (`artifacts_repos_raw_get.response.500.errors`; array of object, required)
  - `code` (`artifacts_repos_raw_get.response.500.errors.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_raw_get.response.500.errors.message`; string, required)
  - `documentation_url` (`artifacts_repos_raw_get.response.500.errors.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_raw_get.response.500.errors.source`; object, optional)
    - `pointer` (`artifacts_repos_raw_get.response.500.errors.source.pointer`; string, optional)
- `messages` (`artifacts_repos_raw_get.response.500.messages`; array of object, required)
  - `code` (`artifacts_repos_raw_get.response.500.messages.code`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `message` (`artifacts_repos_raw_get.response.500.messages.message`; string, required)
  - `documentation_url` (`artifacts_repos_raw_get.response.500.messages.documentation_url`; string, optional)
    - format: `uri`
  - `source` (`artifacts_repos_raw_get.response.500.messages.source`; object, optional)
    - `pointer` (`artifacts_repos_raw_get.response.500.messages.source.pointer`; string, optional)
- `result` (`artifacts_repos_raw_get.response.500.result`; object, required, nullable)
- `success` (`artifacts_repos_raw_get.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/artifacts/namespaces/repos/raw/methods/get/index.md
