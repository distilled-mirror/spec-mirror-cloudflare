---
title: "Get an event category"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an event category

Path: API Reference › Cloudforce One › Threat Intel › Events › Categories

`GET /accounts/{account_id}/cloudforce-one/events/event-categories/by-id/{category_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/event-categories/by-id/{category_id}`

Returns an event category by its ID.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_CategoryRead.path.account_id`; string, required) — Account ID.
- `category_id` (`get_CategoryRead.path.category_id`; string, required) — Category UUID.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events categories get <category-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/event-categories/by-id/$CATEGORY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns a category.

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

- `killChain` (`get_CategoryRead.response.200.killChain`; number, required)
- `name` (`get_CategoryRead.response.200.name`; string, required)
  - example: `"name"`
- `uuid` (`get_CategoryRead.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `mitreAttack` (`get_CategoryRead.response.200.mitreAttack`; array of string, optional)
- `mitreCapec` (`get_CategoryRead.response.200.mitreCapec`; array of string, optional)
- `shortname` (`get_CategoryRead.response.200.shortname`; string, optional)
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

- `errors` (`get_CategoryRead.response.400.errors`; array of object, required)
  - `message` (`get_CategoryRead.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_CategoryRead.response.400.result`; object, required)
- `success` (`get_CategoryRead.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/categories/methods/get/index.md
