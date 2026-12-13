---
title: "Get collection item"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get collection item

Path: API Reference › Cloudforce One › Stakeout › Items

`GET /accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/items/{item_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/items/{item_id}`

Retrieve a single item from a collection by its identifier.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_ItemGet.path.account_id`; string, required)
- `collection_id` (`get_ItemGet.path.collection_id`; string, required)
- `item_id` (`get_ItemGet.path.item_id`; string, required)

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections/$COLLECTION_ID/items/$ITEM_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Item retrieved

#### Example

```json
{
  "result": {
    "created_at": "string",
    "data": {},
    "id": "string",
    "updated_at": "string"
  },
  "success": true
}
```

- `result` (`get_ItemGet.response.200.result`; object, required)
  - `created_at` (`get_ItemGet.response.200.result.created_at`; string, required)
  - `data` (`get_ItemGet.response.200.result.data`; object, required)
  - `id` (`get_ItemGet.response.200.result.id`; string, required)
  - `updated_at` (`get_ItemGet.response.200.result.updated_at`; string, required)
- `success` (`get_ItemGet.response.200.success`; boolean, required)

### 404

Collection or item not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/items/methods/get/index.md
