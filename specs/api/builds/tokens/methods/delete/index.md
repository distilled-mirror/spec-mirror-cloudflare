---
title: "Delete a build token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a build token

Path: API Reference › Builds › Tokens

`DELETE /accounts/{account_id}/builds/tokens/{build_token_uuid}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/tokens/{build_token_uuid}`

Delete a stored build token owned by the current user.

Accepted token permissions (at least one required): `Workers CI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteBuildToken.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `build_token_uuid` (`deleteBuildToken.path.build_token_uuid`; string, required) — UUID of the build token used when deploying the Worker.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf builds tokens delete <build-token-uuid>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/tokens/$BUILD_TOKEN_UUID \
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

- `errors` (`deleteBuildToken.response.200.errors`; array of object, required)
  - `message` (`deleteBuildToken.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`deleteBuildToken.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`deleteBuildToken.response.200.messages`; array of string, required)
- `result` (`deleteBuildToken.response.200.result`; one of, required)
  - one of the following: `object`, `array<object>`
- `success` (`deleteBuildToken.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`deleteBuildToken.response.200.result_info`; object, optional)
  - `count` (`deleteBuildToken.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`deleteBuildToken.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`deleteBuildToken.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`deleteBuildToken.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`deleteBuildToken.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`deleteBuildToken.response.401.errors`; array of object, required)
  - `message` (`deleteBuildToken.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`deleteBuildToken.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`deleteBuildToken.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`deleteBuildToken.response.401.result`; object, required, nullable)
- `success` (`deleteBuildToken.response.401.success`; boolean, required)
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

- `errors` (`deleteBuildToken.response.404.errors`; array of object, required)
  - `message` (`deleteBuildToken.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`deleteBuildToken.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`deleteBuildToken.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`deleteBuildToken.response.404.result`; object, required, nullable)
- `success` (`deleteBuildToken.response.404.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/tokens/methods/delete/index.md
