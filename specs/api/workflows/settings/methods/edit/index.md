---
title: "Update account settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update account settings

Path: API Reference › Workflows › Settings

`PATCH /accounts/{account_id}/workflows/settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/settings`

Updates only the account-level Workflows settings fields present in the request body.

Accepted token permissions (at least one required): `Workers Editor`, `Workers Admin`, `Individual Workers Editor`, `Individual Workers Admin`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`wor-update-workflow-settings.path.account_id`; string, required)

## Request body

_Required._

- `default_retention` (`wor-update-workflow-settings.default_retention`; object, optional) — Default retention applied to instances of this version when they do not set their own retention.
  - `error_retention` (`wor-update-workflow-settings.default_retention.error_retention`; any of, optional) — Specifies the duration in milliseconds or as a string like '5 minutes'.
    - any of the following:
      - `integer` — Specifies the duration in milliseconds.
      - `string`
  - `success_retention` (`wor-update-workflow-settings.default_retention.success_retention`; any of, optional) — Specifies the duration in milliseconds or as a string like '5 minutes'.
    - any of the following:
      - `integer` — Specifies the duration in milliseconds.
      - `string`

## Example request

```json
{
  "default_retention": {
    "error_retention": 0,
    "success_retention": 0
  }
}
```

## Code samples

### cf CLI

```cf
cf workflows settings edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Updated account settings.

#### Example

```json
{
  "errors": [],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "default_retention": {
      "error_retention": -9007199254740991,
      "success_retention": -9007199254740991
    }
  },
  "result_info": {
    "count": 0,
    "cursor": "string",
    "page": 0,
    "per_page": 0,
    "total_count": 0,
    "total_pages": 0
  },
  "success": true
}
```

- `errors` (`wor-update-workflow-settings.response.200.errors`; array of object, required)
  - `code` (`wor-update-workflow-settings.response.200.errors.code`; number, required)
  - `message` (`wor-update-workflow-settings.response.200.errors.message`; string, required)
- `messages` (`wor-update-workflow-settings.response.200.messages`; array of object, required)
  - `code` (`wor-update-workflow-settings.response.200.messages.code`; number, required)
  - `message` (`wor-update-workflow-settings.response.200.messages.message`; string, required)
- `result` (`wor-update-workflow-settings.response.200.result`; object, required)
  - `default_retention` (`wor-update-workflow-settings.response.200.result.default_retention`; object, optional)
    - `error_retention` (`wor-update-workflow-settings.response.200.result.default_retention.error_retention`; integer, optional) — Default error retention in milliseconds.
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
    - `success_retention` (`wor-update-workflow-settings.response.200.result.default_retention.success_retention`; integer, optional) — Default success retention in milliseconds.
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
- `success` (`wor-update-workflow-settings.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-update-workflow-settings.response.200.result_info`; object, optional)
  - `count` (`wor-update-workflow-settings.response.200.result_info.count`; number, required)
  - `per_page` (`wor-update-workflow-settings.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-update-workflow-settings.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-update-workflow-settings.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-update-workflow-settings.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-update-workflow-settings.response.200.result_info.total_pages`; number, optional)

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`wor-update-workflow-settings.response.400.errors`; array of object, required)
  - `code` (`wor-update-workflow-settings.response.400.errors.code`; number, required)
  - `message` (`wor-update-workflow-settings.response.400.errors.message`; string, required)
- `messages` (`wor-update-workflow-settings.response.400.messages`; array of string, required)
- `result` (`wor-update-workflow-settings.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-update-workflow-settings.response.400.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/settings/methods/edit/index.md
