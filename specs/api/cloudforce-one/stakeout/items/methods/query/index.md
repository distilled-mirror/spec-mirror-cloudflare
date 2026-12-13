---
title: "Query collection items"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Query collection items

Path: API Reference › Cloudforce One › Stakeout › Items

`GET /accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/items`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/items`

Retrieves items from a collection with keyset pagination and optional column-based filters

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_ItemQuery.path.account_id`; string, required) — Account ID
- `collection_id` (`get_ItemQuery.path.collection_id`; string, required) — Collection UUID

## Query parameters

- `cursor` (`get_ItemQuery.query.cursor`; string, optional) — Opaque pagination cursor from a previous response. Omit for the first page.
- `limit` (`get_ItemQuery.query.limit`; number, optional) — Items per page
- `q` (`get_ItemQuery.query.q`; string, optional) — Case-insensitive substring search across all columns. Matches any column containing the term. No relevance ranking.
  - maxLength: `500` · minLength: `1`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections/$COLLECTION_ID/items \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Items retrieved successfully

#### Example

```json
{
  "pagination": {
    "cursors": {
      "current": "string",
      "first": "string",
      "next": "string",
      "prev": "string"
    },
    "limit": 0,
    "page": 0,
    "total": 0
  },
  "result": [
    {
      "created_at": "string",
      "data": {},
      "id": "string",
      "updated_at": "string"
    }
  ],
  "success": true
}
```

- `pagination` (`get_ItemQuery.response.200.pagination`; object, required)
  - `cursors` (`get_ItemQuery.response.200.pagination.cursors`; object, required)
    - `current` (`get_ItemQuery.response.200.pagination.cursors.current`; string, required)
    - `first` (`get_ItemQuery.response.200.pagination.cursors.first`; string, required)
    - `next` (`get_ItemQuery.response.200.pagination.cursors.next`; string, required, nullable)
    - `prev` (`get_ItemQuery.response.200.pagination.cursors.prev`; string, required, nullable)
  - `limit` (`get_ItemQuery.response.200.pagination.limit`; number, required)
  - `page` (`get_ItemQuery.response.200.pagination.page`; number, required)
  - `total` (`get_ItemQuery.response.200.pagination.total`; number, required)
- `result` (`get_ItemQuery.response.200.result`; array of object, required)
  - `created_at` (`get_ItemQuery.response.200.result.created_at`; string, required)
  - `data` (`get_ItemQuery.response.200.result.data`; object, required)
  - `id` (`get_ItemQuery.response.200.result.id`; string, required)
  - `updated_at` (`get_ItemQuery.response.200.result.updated_at`; string, required)
- `success` (`get_ItemQuery.response.200.success`; boolean, required)
  - one of `true`

### 400

Invalid cursor

### 404

Collection not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/items/methods/query/index.md
