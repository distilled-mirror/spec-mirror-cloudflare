---
title: "Delete an event category"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an event category

Path: API Reference › Cloudforce One › Threat Intel › Events › Categories

`DELETE /accounts/{account_id}/cloudforce-one/events/event-categories/by-id/{category_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/event-categories/by-id/{category_id}`

Deletes an event category by its ID.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_CategoryDelete.path.account_id`; string, required) — Account ID.
- `category_id` (`delete_CategoryDelete.path.category_id`; string, required) — Category UUID.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events categories delete <category-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/event-categories/by-id/$CATEGORY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the uuid of the deleted category.

#### Example

```json
{
  "uuid": "12345678-1234-1234-1234-1234567890ab"
}
```

- `uuid` (`delete_CategoryDelete.response.200.uuid`; string, required)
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

- `errors` (`delete_CategoryDelete.response.400.errors`; array of object, required)
  - `message` (`delete_CategoryDelete.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_CategoryDelete.response.400.result`; object, required)
- `success` (`delete_CategoryDelete.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/categories/methods/delete/index.md
