---
title: "Retrieve a specific sensitivity group template."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieve a specific sensitivity group template.

Path: API Reference › Zero Trust › DLP › Sensitivity Group Templates

`GET /accounts/{account_id}/dlp/sensitivity_groups/templates/{template_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/sensitivity_groups/templates/{template_id}`

Gets an available sensitivity group template.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-sensitivity-group-template-read.path.account_id`; string, required)
- `template_id` (`dlp-sensitivity-group-template-read.path.template_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust dlp sensitivity-group-templates get <template-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/sensitivity_groups/templates/$TEMPLATE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Sensitivity group template read was successful.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "description": "string",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "levels": [
      {
        "description": "string",
        "name": "string"
      }
    ],
    "name": "string"
  }
}
```

- `errors` (`dlp-sensitivity-group-template-read.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-sensitivity-group-template-read.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-sensitivity-group-template-read.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-sensitivity-group-template-read.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-sensitivity-group-template-read.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-sensitivity-group-template-read.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-sensitivity-group-template-read.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-sensitivity-group-template-read.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-sensitivity-group-template-read.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-sensitivity-group-template-read.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-sensitivity-group-template-read.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-sensitivity-group-template-read.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-sensitivity-group-template-read.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-sensitivity-group-template-read.response.200.result`; object, optional)
  - `description` (`dlp-sensitivity-group-template-read.response.200.result.description`; string, required)
  - `id` (`dlp-sensitivity-group-template-read.response.200.result.id`; string, required)
    - format: `uuid`
  - `levels` (`dlp-sensitivity-group-template-read.response.200.result.levels`; array of object, required)
    - `description` (`dlp-sensitivity-group-template-read.response.200.result.levels.description`; string, required)
    - `name` (`dlp-sensitivity-group-template-read.response.200.result.levels.name`; string, required)
  - `name` (`dlp-sensitivity-group-template-read.response.200.result.name`; string, required)

### 4XX

Sensitivity group template read failed.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`dlp-sensitivity-group-template-read.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-sensitivity-group-template-read.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-sensitivity-group-template-read.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-sensitivity-group-template-read.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/sensitivity-group-templates/methods/get/index.md
