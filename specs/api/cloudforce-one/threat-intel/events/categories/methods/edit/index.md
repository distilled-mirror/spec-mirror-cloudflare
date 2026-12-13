---
title: "Update an event category"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an event category

Path: API Reference › Cloudforce One › Threat Intel › Events › Categories

`PATCH /accounts/{account_id}/cloudforce-one/events/event-categories/by-id/{category_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/event-categories/by-id/{category_id}`

Updates the given fields of an event category and leaves the other fields unchanged.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_CategoryUpdate.path.account_id`; string, required) — Account ID.
- `category_id` (`patch_CategoryUpdate.path.category_id`; string, required) — Category UUID.
  - format: `uuid`

## Request body

- `killChain` (`patch_CategoryUpdate.killChain`; number, optional)
- `mitreAttack` (`patch_CategoryUpdate.mitreAttack`; array of string, optional)
- `mitreCapec` (`patch_CategoryUpdate.mitreCapec`; array of string, optional)
- `name` (`patch_CategoryUpdate.name`; string, optional)
  - example: `"name"`
- `shortname` (`patch_CategoryUpdate.shortname`; string, optional)
  - example: `"shortname"`

## Example request

```json
{
  "killChain": 0,
  "mitreAttack": [
    "T1234"
  ],
  "mitreCapec": [
    "123"
  ],
  "name": "name",
  "shortname": "shortname"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events categories edit <category-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/event-categories/by-id/$CATEGORY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"name","shortname":"shortname"}'
```

## Responses

### 200

Returns the updated category.

#### Example

```json
{
  "killChain": 0,
  "mitreAttack": [
    "T1234"
  ],
  "mitreCapec": [
    "123"
  ],
  "name": "name",
  "shortname": "shortname",
  "uuid": "12345678-1234-1234-1234-1234567890ab"
}
```

- `killChain` (`patch_CategoryUpdate.response.200.killChain`; number, required)
- `name` (`patch_CategoryUpdate.response.200.name`; string, required)
  - example: `"name"`
- `uuid` (`patch_CategoryUpdate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `mitreAttack` (`patch_CategoryUpdate.response.200.mitreAttack`; array of string, optional)
- `mitreCapec` (`patch_CategoryUpdate.response.200.mitreCapec`; array of string, optional)
- `shortname` (`patch_CategoryUpdate.response.200.shortname`; string, optional)
  - example: `"shortname"`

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

- `errors` (`patch_CategoryUpdate.response.400.errors`; array of object, required)
  - `message` (`patch_CategoryUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_CategoryUpdate.response.400.result`; object, required)
- `success` (`patch_CategoryUpdate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/categories/methods/edit/index.md
