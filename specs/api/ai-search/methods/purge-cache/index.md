---
title: "Purge search cache."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Purge search cache.

Path: API Reference › AI Search

`POST /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/purge_cache`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/purge_cache`

Purges all cached search results for an AI Search instance. A new internal cache key is generated, immediately orphaning all prior cached entries.

Accepted token permissions (at least one required): `AI Search Write`, `Auto Rag Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ai-search-namespace-purge-instance-cache.path.account_id`; string, required)
- `id` (`ai-search-namespace-purge-instance-cache.path.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `namespace` (`ai-search-namespace-purge-instance-cache.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Code samples

### cf CLI

```cf
cf ai-search purge-cache <instance-id> \
    --namespace <namespace>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID/purge_cache \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Cache purged successfully.

#### Example

```json
{
  "success": true
}
```

- `success` (`ai-search-namespace-purge-instance-cache.response.200.success`; boolean, required)

### 404

Ai search not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-purge-instance-cache.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-purge-instance-cache.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-purge-instance-cache.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-purge-instance-cache.response.404.success`; boolean, required)
  - one of `false`

### 503

Ai search temporarily unavailable.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

Headers:

- `Retry-After` (`ai-search-namespace-purge-instance-cache.response.503.header.Retry-After`; string, required) — Seconds to wait before retrying.
  - example: `"1"`

Body:

- `errors` (`ai-search-namespace-purge-instance-cache.response.503.errors`; array of object, required)
  - `code` (`ai-search-namespace-purge-instance-cache.response.503.errors.code`; number, required)
  - `message` (`ai-search-namespace-purge-instance-cache.response.503.errors.message`; string, required)
- `success` (`ai-search-namespace-purge-instance-cache.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/methods/purge-cache/index.md
