---
title: "List collections"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List collections

Path: API Reference › Cloudforce One › Stakeout › Collections

`GET /accounts/{account_id}/cloudforce-one/v2/collections`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections`

Retrieves all collections for an account with pagination

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_CollectionList.path.account_id`; string, required) — Account ID

## Query parameters

- `page` (`get_CollectionList.query.page`; number, optional) — Page number
- `limit` (`get_CollectionList.query.limit`; number, optional) — Items per page

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Collections retrieved successfully

#### Example

```json
{
  "pagination": {
    "limit": 0,
    "page": 0,
    "total": 0
  },
  "result": [
    {
      "created_at": "string",
      "created_by": "string",
      "id": "string",
      "item_count": 0,
      "metadata": {},
      "name": "string",
      "status": "string",
      "updated_at": "string"
    }
  ],
  "success": true
}
```

- `pagination` (`get_CollectionList.response.200.pagination`; object, required)
  - `limit` (`get_CollectionList.response.200.pagination.limit`; number, required)
  - `page` (`get_CollectionList.response.200.pagination.page`; number, required)
  - `total` (`get_CollectionList.response.200.pagination.total`; number, required)
- `result` (`get_CollectionList.response.200.result`; array of object, required)
  - `created_at` (`get_CollectionList.response.200.result.created_at`; string, required)
  - `created_by` (`get_CollectionList.response.200.result.created_by`; string, required)
  - `id` (`get_CollectionList.response.200.result.id`; string, required)
  - `item_count` (`get_CollectionList.response.200.result.item_count`; number, required)
  - `name` (`get_CollectionList.response.200.result.name`; string, required)
  - `status` (`get_CollectionList.response.200.result.status`; string, required)
  - `updated_at` (`get_CollectionList.response.200.result.updated_at`; string, required)
  - `metadata` (`get_CollectionList.response.200.result.metadata`; object, optional)
- `success` (`get_CollectionList.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/collections/methods/list/index.md
