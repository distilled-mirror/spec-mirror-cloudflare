---
title: "List indicator types (legacy)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List indicator types (legacy)

> **Deprecated.**

Path: API Reference › Cloudforce One › Threat Intel › Indicators › Types › Legacy

`GET /accounts/{account_id}/cloudforce-one/events/indicatorTypes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/indicatorTypes`

Legacy. Use `threat-intel indicators types list` (`GET /events/indicator-types`) instead.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_LegacyIndicatorTypesList.path.account_id`; string, required) — Account ID.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/indicatorTypes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns a list of indicator types.

#### Example

```json
{
  "items": {
    "type": "string"
  },
  "type": "array"
}
```

- `items` (`get_LegacyIndicatorTypesList.response.200.items`; object, required)
  - `type` (`get_LegacyIndicatorTypesList.response.200.items.type`; string, required)
    - example: `"string"`
- `type` (`get_LegacyIndicatorTypesList.response.200.type`; string, required)
  - example: `"array"`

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

- `errors` (`get_LegacyIndicatorTypesList.response.400.errors`; array of object, required)
  - `message` (`get_LegacyIndicatorTypesList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_LegacyIndicatorTypesList.response.400.result`; object, required)
- `success` (`get_LegacyIndicatorTypesList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/types/legacy/methods/list/index.md
