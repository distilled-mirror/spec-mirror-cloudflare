---
title: "Delete a tag category"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a tag category

Path: API Reference › Cloudforce One › Threat Intel › Tags › Categories

`DELETE /accounts/{account_id}/cloudforce-one/events/tag-categories/{category_uuid}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tag-categories/{category_uuid}`

Deletes a tag category by its UUID.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_TagCategoryDelete.path.account_id`; string, required) — Account ID.
- `category_uuid` (`delete_TagCategoryDelete.path.category_uuid`; string, required) — Tag Category UUID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags categories delete <category-uuid>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tag-categories/$CATEGORY_UUID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the uuid of the deleted tag category.

#### Example

```json
{
  "uuid": "12345678-1234-1234-1234-1234567890ab"
}
```

- `uuid` (`delete_TagCategoryDelete.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`delete_TagCategoryDelete.response.400.errors`; array of object, required)
  - `message` (`delete_TagCategoryDelete.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_TagCategoryDelete.response.400.result`; object, required)
- `success` (`delete_TagCategoryDelete.response.400.success`; boolean, required)

### 404

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`delete_TagCategoryDelete.response.404.errors`; array of object, required)
  - `message` (`delete_TagCategoryDelete.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_TagCategoryDelete.response.404.result`; object, required)
- `success` (`delete_TagCategoryDelete.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/categories/methods/delete/index.md
