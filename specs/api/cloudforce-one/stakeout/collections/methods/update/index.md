---
title: "Update collection"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update collection

Path: API Reference › Cloudforce One › Stakeout › Collections

`PATCH /accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}`

Updates collection name and/or metadata. Schema (columns) cannot be modified.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_CollectionUpdate.path.account_id`; string, required) — Account ID
- `collection_id` (`patch_CollectionUpdate.path.collection_id`; string, required) — Collection UUID

## Request body

- `metadata` (`patch_CollectionUpdate.metadata`; object, optional)
  - `description` (`patch_CollectionUpdate.metadata.description`; string, optional) — Collection description
  - `project_id` (`patch_CollectionUpdate.metadata.project_id`; string, optional) — Project ID
  - `tags` (`patch_CollectionUpdate.metadata.tags`; array of string, optional)
- `name` (`patch_CollectionUpdate.name`; string, optional) — Collection name

## Example request

```json
{
  "metadata": {
    "description": "string",
    "project_id": "string",
    "tags": [
      "string"
    ]
  },
  "name": "string"
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections/$COLLECTION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Collection updated successfully

#### Example

```json
{
  "result": {
    "created_at": "string",
    "created_by": "string",
    "id": "string",
    "item_count": 0,
    "metadata": {},
    "name": "string",
    "status": "string",
    "updated_at": "string"
  },
  "success": true
}
```

- `result` (`patch_CollectionUpdate.response.200.result`; object, required)
  - `created_at` (`patch_CollectionUpdate.response.200.result.created_at`; string, required)
  - `created_by` (`patch_CollectionUpdate.response.200.result.created_by`; string, required)
  - `id` (`patch_CollectionUpdate.response.200.result.id`; string, required)
  - `item_count` (`patch_CollectionUpdate.response.200.result.item_count`; number, required)
  - `name` (`patch_CollectionUpdate.response.200.result.name`; string, required)
  - `status` (`patch_CollectionUpdate.response.200.result.status`; string, required)
  - `updated_at` (`patch_CollectionUpdate.response.200.result.updated_at`; string, required)
  - `metadata` (`patch_CollectionUpdate.response.200.result.metadata`; object, optional)
- `success` (`patch_CollectionUpdate.response.200.success`; boolean, required)
  - one of `true`

### 404

Collection not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/collections/methods/update/index.md
