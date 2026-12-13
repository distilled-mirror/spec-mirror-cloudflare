---
title: "Delete collection"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete collection

Path: API Reference › Cloudforce One › Stakeout › Collections

`DELETE /accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}`

Deletes a collection and all its items. This action cannot be undone. The Durable Object storage is deleted asynchronously.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_CollectionDelete.path.account_id`; string, required) — Account ID
- `collection_id` (`delete_CollectionDelete.path.collection_id`; string, required) — Collection UUID

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections/$COLLECTION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Collection deleted successfully

#### Example

```json
{
  "errors": [
    {}
  ],
  "messages": [
    {}
  ],
  "success": true
}
```

- `errors` (`delete_CollectionDelete.response.200.errors`; array of object, required)
- `messages` (`delete_CollectionDelete.response.200.messages`; array of object, required)
- `success` (`delete_CollectionDelete.response.200.success`; boolean, required)
  - one of `true`

### 404

Collection not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/collections/methods/delete/index.md
