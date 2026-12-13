---
title: "Get account settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get account settings

Path: API Reference › Workflows › Settings

`GET /accounts/{account_id}/workflows/settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/settings`

Retrieves account-level Workflows settings, such as the default instance retention.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`wor-get-workflow-settings.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf workflows settings get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Account settings.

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

- `errors` (`wor-get-workflow-settings.response.200.errors`; array of object, required)
  - `code` (`wor-get-workflow-settings.response.200.errors.code`; number, required)
  - `message` (`wor-get-workflow-settings.response.200.errors.message`; string, required)
- `messages` (`wor-get-workflow-settings.response.200.messages`; array of object, required)
  - `code` (`wor-get-workflow-settings.response.200.messages.code`; number, required)
  - `message` (`wor-get-workflow-settings.response.200.messages.message`; string, required)
- `result` (`wor-get-workflow-settings.response.200.result`; object, required)
  - `default_retention` (`wor-get-workflow-settings.response.200.result.default_retention`; object, optional)
    - `error_retention` (`wor-get-workflow-settings.response.200.result.default_retention.error_retention`; integer, optional) — Default error retention in milliseconds.
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
    - `success_retention` (`wor-get-workflow-settings.response.200.result.default_retention.success_retention`; integer, optional) — Default success retention in milliseconds.
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
- `success` (`wor-get-workflow-settings.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-get-workflow-settings.response.200.result_info`; object, optional)
  - `count` (`wor-get-workflow-settings.response.200.result_info.count`; number, required)
  - `per_page` (`wor-get-workflow-settings.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-get-workflow-settings.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-get-workflow-settings.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-get-workflow-settings.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-get-workflow-settings.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-get-workflow-settings.response.400.errors`; array of object, required)
  - `code` (`wor-get-workflow-settings.response.400.errors.code`; number, required)
  - `message` (`wor-get-workflow-settings.response.400.errors.message`; string, required)
- `messages` (`wor-get-workflow-settings.response.400.messages`; array of string, required)
- `result` (`wor-get-workflow-settings.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-get-workflow-settings.response.400.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/settings/methods/get/index.md
