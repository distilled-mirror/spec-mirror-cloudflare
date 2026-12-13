---
title: "Set build variables"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set build variables

Path: API Reference › Builds › Triggers › Environment Variables

`PATCH /accounts/{account_id}/builds/triggers/{trigger_uuid}/environment_variables`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/triggers/{trigger_uuid}/environment_variables`

Add or replace build-time variables and secrets without changing unspecified keys.

Accepted token permissions (at least one required): `Workers CI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`upsertEnvironmentVariables.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `trigger_uuid` (`upsertEnvironmentVariables.path.trigger_uuid`; string, required) — Trigger UUID.
  - format: `uuid`

## Request body

_Required._

Type: `map<object>`

- example: `{"API_KEY":{"is_secret":true,"value":"secret-key"},"NODE_ENV":{"is_secret":false,"value":"production"}}`

## Example request

```json
{
  "API_KEY": {
    "is_secret": true,
    "value": "secret-key"
  },
  "NODE_ENV": {
    "is_secret": false,
    "value": "production"
  }
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/triggers/$TRIGGER_UUID/environment_variables \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"API_KEY":{"is_secret":true,"value":"secret-key"},"NODE_ENV":{"is_secret":false,"value":"production"}}'
```

## Responses

### 200

Environment variables updated successfully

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

- `errors` (`upsertEnvironmentVariables.response.200.errors`; array of object, required)
  - `message` (`upsertEnvironmentVariables.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`upsertEnvironmentVariables.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`upsertEnvironmentVariables.response.200.messages`; array of string, required)
- `result` (`upsertEnvironmentVariables.response.200.result`; map of object, required)
  - example: `{"API_KEY":{"created_on":"2023-01-01T00:00:00Z","is_secret":true,"value":null},"NODE_ENV":{"created_on":"2023-01-01T00:00:00Z","is_secret":false,"value":"production"}}`
- `success` (`upsertEnvironmentVariables.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`upsertEnvironmentVariables.response.200.result_info`; object, optional)
  - `count` (`upsertEnvironmentVariables.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`upsertEnvironmentVariables.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`upsertEnvironmentVariables.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`upsertEnvironmentVariables.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`upsertEnvironmentVariables.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`upsertEnvironmentVariables.response.401.errors`; array of object, required)
  - `message` (`upsertEnvironmentVariables.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`upsertEnvironmentVariables.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`upsertEnvironmentVariables.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`upsertEnvironmentVariables.response.401.result`; object, required, nullable)
- `success` (`upsertEnvironmentVariables.response.401.success`; boolean, required)
  - example: `false`

### 404

Resource not found

#### Example

```json
{
  "errors": [
    {
      "code": 12000,
      "message": "Not found"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`upsertEnvironmentVariables.response.404.errors`; array of object, required)
  - `message` (`upsertEnvironmentVariables.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`upsertEnvironmentVariables.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`upsertEnvironmentVariables.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`upsertEnvironmentVariables.response.404.result`; object, required, nullable)
- `success` (`upsertEnvironmentVariables.response.404.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/triggers/environment-variables/methods/edit/index.md
