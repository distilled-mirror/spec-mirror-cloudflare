---
title: "Create build token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create build token

Path: API Reference › Builds › Tokens

`POST /accounts/{account_id}/builds/tokens`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/tokens`

Create a new build authentication token

Accepted token permissions (at least one required): `Workers CI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`createBuildToken.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`

## Request body

_Required._

- `build_token_name` (`createBuildToken.build_token_name`; string, required)
  - example: `"My Build Token"`
- `build_token_secret` (`createBuildToken.build_token_secret`; string, required)
  - example: `"super-secret-token"`
- `cloudflare_token_id` (`createBuildToken.cloudflare_token_id`; string, required)
  - example: `"cf-token-123"`

## Example request

```json
{
  "build_token_name": "My Build Token",
  "build_token_secret": "super-secret-token",
  "cloudflare_token_id": "cf-token-123"
}
```

## Code samples

### cf CLI

```cf
cf builds tokens create \
    --build-token-name <build-token-name> \
    --build-token-secret <build-token-secret> \
    --cloudflare-token-id <cloudflare-token-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/tokens \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"build_token_name":"My Build Token","build_token_secret":"super-secret-token","cloudflare_token_id":"cf-token-123"}'
```

## Responses

### 200

Build token created successfully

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
    "build_token_name": "My Build Token",
    "build_token_uuid": "1c10a4ff-51e0-4299-b6fb-452049829753",
    "cloudflare_token_id": "cf-token-123",
    "owner_type": "user"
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

- `errors` (`createBuildToken.response.200.errors`; array of object, required)
  - `message` (`createBuildToken.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`createBuildToken.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`createBuildToken.response.200.messages`; array of string, required)
- `result` (`createBuildToken.response.200.result`; object, required)
  - `build_token_name` (`createBuildToken.response.200.result.build_token_name`; string, optional)
    - example: `"My Build Token"`
  - `build_token_uuid` (`createBuildToken.response.200.result.build_token_uuid`; string, optional) — UUID of the build token used when deploying the Worker.
    - format: `uuid`
  - `cloudflare_token_id` (`createBuildToken.response.200.result.cloudflare_token_id`; string, optional)
    - example: `"cf-token-123"`
  - `owner_type` (`createBuildToken.response.200.result.owner_type`; string, optional)
    - example: `"user"`
- `success` (`createBuildToken.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`createBuildToken.response.200.result_info`; object, optional)
  - `count` (`createBuildToken.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`createBuildToken.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`createBuildToken.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`createBuildToken.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`createBuildToken.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`createBuildToken.response.401.errors`; array of object, required)
  - `message` (`createBuildToken.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`createBuildToken.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`createBuildToken.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`createBuildToken.response.401.result`; object, required, nullable)
- `success` (`createBuildToken.response.401.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/tokens/methods/create/index.md
