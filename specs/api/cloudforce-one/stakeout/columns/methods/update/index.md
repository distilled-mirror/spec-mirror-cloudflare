---
title: "Update column"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update column

Path: API Reference › Cloudforce One › Stakeout › Columns

`PATCH /accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/columns/{column_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/columns/{column_id}`

Update name, type, required, or position of a column.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_ColumnUpdate.path.account_id`; string, required)
- `collection_id` (`patch_ColumnUpdate.path.collection_id`; string, required)
- `column_id` (`patch_ColumnUpdate.path.column_id`; string, required) — Column UUID

## Request body

- `name` (`patch_ColumnUpdate.name`; string, optional) — New column name (must be unique)
- `position` (`patch_ColumnUpdate.position`; number, optional) — Column display order
- `required` (`patch_ColumnUpdate.required`; boolean, optional) — Whether column is required
- `type` (`patch_ColumnUpdate.type`; string, optional) — Column type: text, number, boolean, or date
  - one of `"text"`, `"number"`, `"boolean"`, `"date"`

## Example request

```json
{
  "name": "string",
  "position": 0,
  "required": true,
  "type": "text"
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections/$COLLECTION_ID/columns/$COLUMN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Column updated successfully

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

- `result` (`patch_ColumnUpdate.response.200.result`; object, required)
  - `id` (`patch_ColumnUpdate.response.200.result.id`; string, required)
  - `name` (`patch_ColumnUpdate.response.200.result.name`; string, required)
  - `position` (`patch_ColumnUpdate.response.200.result.position`; number, required)
  - `required` (`patch_ColumnUpdate.response.200.result.required`; boolean, required)
  - `type` (`patch_ColumnUpdate.response.200.result.type`; string, required)

### 400

Invalid request (validation error)

### 404

Collection or column not found

### 409

New column name conflicts with existing column


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/columns/methods/update/index.md
