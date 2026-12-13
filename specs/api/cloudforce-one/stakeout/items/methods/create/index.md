---
title: "Create item(s)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create item(s)

Path: API Reference › Cloudforce One › Stakeout › Items

`POST /accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/items`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections/{collection_id}/items`

Create one or more items in a collection. Supports single item (data field) or bulk creation (data array). Item data is validated against the collection schema.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_ItemCreate.path.account_id`; string, required)
- `collection_id` (`post_ItemCreate.path.collection_id`; string, required)

## Request body

Any of the following:

- `object`
  - `data` (`post_ItemCreate.1.data`; object, required) — Single item data matching collection schema
- `object`
  - `data` (`post_ItemCreate.2.data`; array of object, required) — Array of items to create (max 1000)

## Example request

```json
{
  "data": {}
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections/$COLLECTION_ID/items \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"data":{}}'
```

## Responses

### 201

Item(s) created successfully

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

Every option has:

- `success` (`<option>.success`; boolean, required)
  - one of `true`

Any of the following, each adding:

- `object` (`post_ItemCreate.response.201.1`)
  - `result` (`post_ItemCreate.response.201.1.result`; object, required)
    - `created_at` (`post_ItemCreate.response.201.1.result.created_at`; string, required)
    - `data` (`post_ItemCreate.response.201.1.result.data`; object, required)
    - `id` (`post_ItemCreate.response.201.1.result.id`; string, required)
    - `updated_at` (`post_ItemCreate.response.201.1.result.updated_at`; string, required)
- `object` (`post_ItemCreate.response.201.2`)
  - `result` (`post_ItemCreate.response.201.2.result`; object, required)
    - `inserted` (`post_ItemCreate.response.201.2.result.inserted`; number, required)
    - `errors` (`post_ItemCreate.response.201.2.result.errors`; array of object, optional)
      - `data` (`post_ItemCreate.response.201.2.result.errors.data`; object, required)
      - `error` (`post_ItemCreate.response.201.2.result.errors.error`; string, required)
      - `index` (`post_ItemCreate.response.201.2.result.errors.index`; number, required)
    - `failed` (`post_ItemCreate.response.201.2.result.failed`; number, optional)

### 400

Validation error

### 404

Collection not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/items/methods/create/index.md
