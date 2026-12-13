---
title: "Update collection item"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update collection item

Path: API Reference › Cloudforce One › Stakeout › Items

`PATCH /accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/items/{item_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/items/{item_id}`

Update an item in a collection with partial data.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_ItemUpdate.path.account_id`; string, required)
- `collection_id` (`patch_ItemUpdate.path.collection_id`; string, required)
- `item_id` (`patch_ItemUpdate.path.item_id`; string, required)

## Request body

- `data` (`patch_ItemUpdate.data`; object, required)

## Example request

```json
{
  "data": {}
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections/$COLLECTION_ID/items/$ITEM_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"data":{}}'
```

## Responses

### 200

Item updated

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

- `result` (`patch_ItemUpdate.response.200.result`; object, required)
  - `created_at` (`patch_ItemUpdate.response.200.result.created_at`; string, required)
  - `data` (`patch_ItemUpdate.response.200.result.data`; object, required)
  - `id` (`patch_ItemUpdate.response.200.result.id`; string, required)
  - `updated_at` (`patch_ItemUpdate.response.200.result.updated_at`; string, required)
- `success` (`patch_ItemUpdate.response.200.success`; boolean, required)

### 400

Validation error

### 404

Collection or item not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/items/methods/update/index.md
