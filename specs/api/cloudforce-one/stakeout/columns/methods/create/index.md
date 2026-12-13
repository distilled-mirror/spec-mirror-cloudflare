---
title: "Add column to collection"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add column to collection

Path: API Reference › Cloudforce One › Stakeout › Columns

`POST /accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/columns`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/columns`

Adds a new column to an existing collection schema. Existing items will have NULL for the new column unless a default value is provided.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_ColumnAdd.path.account_id`; string, required) — Account ID
  - example: `"10d79d097895ae7ed7942a2b3832186c"`
- `collection_id` (`post_ColumnAdd.path.collection_id`; string, required) — Collection UUID
  - example: `"550e8400-e29b-41d4-a716-446655440000"`

## Request body

- `name` (`post_ColumnAdd.name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_]+$`
- `type` (`post_ColumnAdd.type`; string, required)
  - one of `"text"`, `"number"`, `"boolean"`, `"date"`
- `default` (`post_ColumnAdd.default`; object, optional, nullable)
- `required` (`post_ColumnAdd.required`; boolean, optional)
  - default: `false`

## Example request

```json
{
  "default": {},
  "name": "string",
  "required": false,
  "type": "text"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections/$COLLECTION_ID/columns \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>","type":"text"}'
```

## Responses

### 200

Column added successfully

#### Example

```json
{
  "result": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "position": 0,
    "required": true,
    "type": "text"
  },
  "success": true
}
```

- `result` (`post_ColumnAdd.response.200.result`; object, required)
  - `id` (`post_ColumnAdd.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`post_ColumnAdd.response.200.result.name`; string, required)
  - `position` (`post_ColumnAdd.response.200.result.position`; number, required)
  - `required` (`post_ColumnAdd.response.200.result.required`; boolean, required)
  - `type` (`post_ColumnAdd.response.200.result.type`; string, required)
    - one of `"text"`, `"number"`, `"boolean"`, `"date"`
- `success` (`post_ColumnAdd.response.200.success`; boolean, required)

### 404

Collection not found

### 409

Column with this name already exists


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/columns/methods/create/index.md
