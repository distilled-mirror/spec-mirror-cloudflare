---
title: "Delete a build variable"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a build variable

Path: API Reference › Builds › Triggers › Environment Variables

`DELETE /accounts/{account_id}/builds/triggers/{trigger_uuid}/environment_variables/{environment_variable_key}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/triggers/{trigger_uuid}/environment_variables/{environment_variable_key}`

Delete one build-time variable or secret by key.

Accepted token permissions (at least one required): `Workers CI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteEnvironmentVariable.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `trigger_uuid` (`deleteEnvironmentVariable.path.trigger_uuid`; string, required) — Trigger UUID.
  - format: `uuid`
- `environment_variable_key` (`deleteEnvironmentVariable.path.environment_variable_key`; string, required) — Environment variable key.
  - example: `"NODE_ENV"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/triggers/$TRIGGER_UUID/environment_variables/$ENVIRONMENT_VARIABLE_KEY \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Operation successful

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": null,
  "success": true
}
```

- `errors` (`deleteEnvironmentVariable.response.200.errors`; array of object, required)
  - `message` (`deleteEnvironmentVariable.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`deleteEnvironmentVariable.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`deleteEnvironmentVariable.response.200.messages`; array of string, required)
- `result` (`deleteEnvironmentVariable.response.200.result`; one of, required)
  - one of the following: `object`, `array<object>`
- `success` (`deleteEnvironmentVariable.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`deleteEnvironmentVariable.response.200.result_info`; object, optional)
  - `count` (`deleteEnvironmentVariable.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`deleteEnvironmentVariable.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`deleteEnvironmentVariable.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`deleteEnvironmentVariable.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`deleteEnvironmentVariable.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`deleteEnvironmentVariable.response.401.errors`; array of object, required)
  - `message` (`deleteEnvironmentVariable.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`deleteEnvironmentVariable.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`deleteEnvironmentVariable.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`deleteEnvironmentVariable.response.401.result`; object, required, nullable)
- `success` (`deleteEnvironmentVariable.response.401.success`; boolean, required)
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

- `errors` (`deleteEnvironmentVariable.response.404.errors`; array of object, required)
  - `message` (`deleteEnvironmentVariable.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`deleteEnvironmentVariable.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`deleteEnvironmentVariable.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`deleteEnvironmentVariable.response.404.result`; object, required, nullable)
- `success` (`deleteEnvironmentVariable.response.404.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/triggers/environment-variables/methods/delete/index.md
