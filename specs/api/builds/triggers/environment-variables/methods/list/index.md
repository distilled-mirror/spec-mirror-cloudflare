---
title: "List build variables"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List build variables

Path: API Reference › Builds › Triggers › Environment Variables

`GET /accounts/{account_id}/builds/triggers/{trigger_uuid}/environment_variables`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/triggers/{trigger_uuid}/environment_variables`

List build-time variables configured for a trigger. Secret values are not returned.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers CI Write`, `Workers CI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`listEnvironmentVariables.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `trigger_uuid` (`listEnvironmentVariables.path.trigger_uuid`; string, required) — Trigger UUID.
  - format: `uuid`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/triggers/$TRIGGER_UUID/environment_variables \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Environment variables retrieved successfully

#### Example

```json
{
  "errors": [
    {
      "code": 12000,
      "message": "Not found"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {
    "API_KEY": {
      "created_on": "2023-01-01T00:00:00Z",
      "is_secret": true,
      "value": null
    },
    "NODE_ENV": {
      "created_on": "2023-01-01T00:00:00Z",
      "is_secret": false,
      "value": "production"
    }
  },
  "result_info": {
    "count": 25,
    "page": 1,
    "per_page": 50,
    "total_count": 150,
    "total_pages": 3
  },
  "success": true
}
```

- `errors` (`listEnvironmentVariables.response.200.errors`; array of object, required)
  - `message` (`listEnvironmentVariables.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`listEnvironmentVariables.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`listEnvironmentVariables.response.200.messages`; array of string, required)
- `result` (`listEnvironmentVariables.response.200.result`; map of object, required)
  - example: `{"API_KEY":{"created_on":"2023-01-01T00:00:00Z","is_secret":true,"value":null},"NODE_ENV":{"created_on":"2023-01-01T00:00:00Z","is_secret":false,"value":"production"}}`
- `success` (`listEnvironmentVariables.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`listEnvironmentVariables.response.200.result_info`; object, optional)
  - `count` (`listEnvironmentVariables.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`listEnvironmentVariables.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`listEnvironmentVariables.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`listEnvironmentVariables.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`listEnvironmentVariables.response.200.result_info.total_pages`; integer, optional)
    - example: `3`

### 401

Authentication required

#### Example

```json
{
  "errors": [
    {
      "code": 12005,
      "message": "Missing token from authorization header"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`listEnvironmentVariables.response.401.errors`; array of object, required)
  - `message` (`listEnvironmentVariables.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`listEnvironmentVariables.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`listEnvironmentVariables.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`listEnvironmentVariables.response.401.result`; object, required, nullable)
- `success` (`listEnvironmentVariables.response.401.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/triggers/environment-variables/methods/list/index.md
