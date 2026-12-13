---
title: "Delete collection item"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete collection item

Path: API Reference › Cloudforce One › Stakeout › Items

`DELETE /accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/items/{item_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/items/{item_id}`

Delete an item from a collection by its identifier.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_ItemDelete.path.account_id`; string, required)
- `collection_id` (`delete_ItemDelete.path.collection_id`; string, required)
- `item_id` (`delete_ItemDelete.path.item_id`; string, required)

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections/$COLLECTION_ID/items/$ITEM_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Item deleted

#### Example

```json
{
  "result": {
    "deleted": true
  },
  "success": true
}
```

- `result` (`delete_ItemDelete.response.200.result`; object, required)
  - `deleted` (`delete_ItemDelete.response.200.result.deleted`; boolean, required)
- `success` (`delete_ItemDelete.response.200.success`; boolean, required)

### 404

Collection or item not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/items/methods/delete/index.md
