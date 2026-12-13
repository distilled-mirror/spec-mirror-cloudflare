---
title: "Files"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Files

Path: API Reference › Autorag

`GET /accounts/{account_id}/autorag/rags/{id}/files`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/autorag/rags/{id}/files`

Lists files indexed by an AutoRAG.

Accepted token permissions (at least one required): `AI Search Write`, `AI Search Read`, `Auto Rag Write`, `Auto Rag Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`autorag-config-files.path.id`; string, required) — rag id
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-rag"`
- `account_id` (`autorag-config-files.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`

## Query parameters

- `page` (`autorag-config-files.query.page`; integer, optional)
  - minimum: `1` · default: `1`
- `per_page` (`autorag-config-files.query.per_page`; integer, optional)
  - maximum: `50` · minimum: `0` · default: `20`
- `search` (`autorag-config-files.query.search`; string, optional)
- `status` (`autorag-config-files.query.status`; string, optional)
  - one of `"completed"`, `"queued"`, `"running"`, `"error"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/autorag/rags/$ID/files \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the AI Search files

#### Example

```json
{
  "result": [
    {
      "error": "string",
      "key": "string"
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 20,
    "total_count": 0
  },
  "success": true
}
```

- `result` (`autorag-config-files.response.200.result`; array of object, required)
  - `error` (`autorag-config-files.response.200.result.error`; string, required)
  - `key` (`autorag-config-files.response.200.result.key`; string, required)
- `result_info` (`autorag-config-files.response.200.result_info`; object, required)
  - `count` (`autorag-config-files.response.200.result_info.count`; integer, required)
  - `page` (`autorag-config-files.response.200.result_info.page`; integer, required)
  - `total_count` (`autorag-config-files.response.200.result_info.total_count`; integer, required)
  - `per_page` (`autorag-config-files.response.200.result_info.per_page`; integer, optional)
    - maximum: `50` · minimum: `5` · default: `20`
- `success` (`autorag-config-files.response.200.success`; boolean, required)

### 404

autorag_not_found

#### Example

```json
{
  "errors": [
    {
      "code": 7002,
      "message": "autorag_not_found"
    }
  ],
  "success": false
}
```

- `errors` (`autorag-config-files.response.404.errors`; array of object, required)
  - `code` (`autorag-config-files.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`autorag-config-files.response.404.errors.message`; string, required)
    - example: `"autorag_not_found"`
- `success` (`autorag-config-files.response.404.success`; boolean, required)
  - one of `false`

### 503

unable_to_connect_to_autorag

#### Example

```json
{
  "errors": [
    {
      "code": 7017,
      "message": "unable_to_connect_to_autorag"
    }
  ],
  "success": false
}
```

- `errors` (`autorag-config-files.response.503.errors`; array of object, required)
  - `code` (`autorag-config-files.response.503.errors.code`; number, required)
    - example: `7017`
  - `message` (`autorag-config-files.response.503.errors.message`; string, required)
    - example: `"unable_to_connect_to_autorag"`
- `success` (`autorag-config-files.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/autorag/methods/files/index.md
