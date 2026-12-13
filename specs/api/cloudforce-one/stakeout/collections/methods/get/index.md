---
title: "Get collection"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get collection

Path: API Reference › Cloudforce One › Stakeout › Collections

`GET /accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}`

Retrieves a single collection by ID with its schema and metadata

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_CollectionGet.path.account_id`; string, required) — Account ID
- `collection_id` (`get_CollectionGet.path.collection_id`; string, required) — Collection UUID

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections/$COLLECTION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Collection retrieved successfully

#### Example

```json
{
  "result": {
    "columns": [
      {
        "default": {},
        "id": "string",
        "name": "string",
        "position": 0,
        "required": true,
        "type": "string"
      }
    ],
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

- `result` (`get_CollectionGet.response.200.result`; object, required)
  - `columns` (`get_CollectionGet.response.200.result.columns`; array of object, required)
    - `id` (`get_CollectionGet.response.200.result.columns.id`; string, required)
    - `name` (`get_CollectionGet.response.200.result.columns.name`; string, required)
    - `position` (`get_CollectionGet.response.200.result.columns.position`; number, required)
    - `required` (`get_CollectionGet.response.200.result.columns.required`; boolean, required)
    - `type` (`get_CollectionGet.response.200.result.columns.type`; string, required)
    - `default` (`get_CollectionGet.response.200.result.columns.default`; object, optional, nullable)
  - `created_at` (`get_CollectionGet.response.200.result.created_at`; string, required)
  - `created_by` (`get_CollectionGet.response.200.result.created_by`; string, required)
  - `id` (`get_CollectionGet.response.200.result.id`; string, required)
  - `item_count` (`get_CollectionGet.response.200.result.item_count`; number, required)
  - `name` (`get_CollectionGet.response.200.result.name`; string, required)
  - `status` (`get_CollectionGet.response.200.result.status`; string, required)
  - `updated_at` (`get_CollectionGet.response.200.result.updated_at`; string, required)
  - `metadata` (`get_CollectionGet.response.200.result.metadata`; object, optional)
- `success` (`get_CollectionGet.response.200.success`; boolean, required)
  - one of `true`

### 404

Collection not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/collections/methods/get/index.md
