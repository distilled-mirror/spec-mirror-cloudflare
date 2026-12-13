---
title: "Search items (advanced filtering)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search items (advanced filtering)

Path: API Reference › Cloudforce One › Stakeout › Items

`POST /accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/search`

Search collection items with advanced filtering. Supports operators (eq, neq, gt, lt, gte, lte, contains, is_empty, is_not_empty) and AND/OR logic for complex queries.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_ItemSearch.path.account_id`; string, required) — Account ID
- `collection_id` (`post_ItemSearch.path.collection_id`; string, required) — Collection UUID

## Request body

- `cursor` (`post_ItemSearch.cursor`; string, optional)
- `filter` (`post_ItemSearch.filter`; one of, optional) — Recursive filter supporting AND/OR nesting of conditions. Can be either a leaf condition (field/op/value) or a logical group (and/or array of nested filters).
  - one of the following:
    - `object`
      - `field` (`post_ItemSearch.filter.1.field`; string, required) — Column name to filter on
      - `op` (`post_ItemSearch.filter.1.op`; string, required) — Comparison operator
        - one of `"eq"`, `"neq"`, `"gt"`, `"lt"`, `"gte"`, `"lte"`, `"contains"`, `"is_empty"`, `"is_not_empty"`
      - `value` (`post_ItemSearch.filter.1.value`; one of, optional) — Value to compare against (not needed for is_empty/is_not_empty)
        - one of the following:
          - `string`
          - `number`
          - `boolean`
          - `array<one of>`
            - one of the following:
              - `string`
              - `number`
              - `boolean`
              - `object`
          - `object`
    - `object`
      - `and` (`post_ItemSearch.filter.2.and`; array of object, required) — All conditions must match (AND logic). Each item can recursively contain more filters.
    - `object`
      - `or` (`post_ItemSearch.filter.3.or`; array of object, required) — At least one condition must match (OR logic). Each item can recursively contain more filters.
- `limit` (`post_ItemSearch.limit`; integer, optional)
  - maximum: `100` · minimum: `1` · default: `20`
- `q` (`post_ItemSearch.q`; string, optional) — Case-insensitive substring search across all columns. Matches any column containing the term. No relevance ranking.
  - maxLength: `500` · minLength: `1`
- `sort` (`post_ItemSearch.sort`; object, optional)
  - `field` (`post_ItemSearch.sort.field`; string, required) — Column name to sort by
  - `order` (`post_ItemSearch.sort.order`; string, optional)
    - one of `"asc"`, `"desc"` · default: `"asc"`

## Example request

```json
{
  "cursor": "string",
  "filter": {
    "field": "string",
    "op": "eq",
    "value": "string"
  },
  "limit": 20,
  "q": "string",
  "sort": {
    "field": "string",
    "order": "asc"
  }
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections/$COLLECTION_ID/search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Items matching search criteria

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

- `pagination` (`post_ItemSearch.response.200.pagination`; object, required)
  - `cursors` (`post_ItemSearch.response.200.pagination.cursors`; object, required)
    - `current` (`post_ItemSearch.response.200.pagination.cursors.current`; string, required)
    - `first` (`post_ItemSearch.response.200.pagination.cursors.first`; string, required)
    - `next` (`post_ItemSearch.response.200.pagination.cursors.next`; string, required, nullable)
    - `prev` (`post_ItemSearch.response.200.pagination.cursors.prev`; string, required, nullable)
  - `limit` (`post_ItemSearch.response.200.pagination.limit`; number, required)
  - `page` (`post_ItemSearch.response.200.pagination.page`; number, required)
  - `total` (`post_ItemSearch.response.200.pagination.total`; number, required)
- `result` (`post_ItemSearch.response.200.result`; array of object, required)
  - `created_at` (`post_ItemSearch.response.200.result.created_at`; string, required)
  - `data` (`post_ItemSearch.response.200.result.data`; object, required)
  - `id` (`post_ItemSearch.response.200.result.id`; string, required)
  - `updated_at` (`post_ItemSearch.response.200.result.updated_at`; string, required)
- `success` (`post_ItemSearch.response.200.success`; boolean, required)
  - one of `true`

### 400

Invalid filter syntax or cursor

### 404

Collection not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/items/methods/search/index.md
