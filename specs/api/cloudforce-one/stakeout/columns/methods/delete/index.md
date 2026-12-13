---
title: "Delete column"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete column

Path: API Reference › Cloudforce One › Stakeout › Columns

`DELETE /accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/columns/{column_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/columns/{column_id}`

Delete a column from the collection schema. Data is preserved as orphaned UUID keys (forensic safety) and filtered from API responses.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_ColumnDelete.path.account_id`; string, required)
- `collection_id` (`delete_ColumnDelete.path.collection_id`; string, required)
- `column_id` (`delete_ColumnDelete.path.column_id`; string, required) — Column UUID

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections/$COLLECTION_ID/columns/$COLUMN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Column deleted successfully

#### Example

```json
{
  "result": {
    "id": "string",
    "name": "string",
    "position": 0,
    "required": true,
    "type": "string"
  }
}
```

- `result` (`delete_ColumnDelete.response.200.result`; object, required)
  - `id` (`delete_ColumnDelete.response.200.result.id`; string, required)
  - `name` (`delete_ColumnDelete.response.200.result.name`; string, required)
  - `position` (`delete_ColumnDelete.response.200.result.position`; number, required)
  - `required` (`delete_ColumnDelete.response.200.result.required`; boolean, required)
  - `type` (`delete_ColumnDelete.response.200.result.type`; string, required)

### 400

Cannot delete imported column

### 404

Collection or column not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/columns/methods/delete/index.md
