---
title: "List build tokens"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List build tokens

Path: API Reference › Builds › Tokens

`GET /accounts/{account_id}/builds/tokens`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/tokens`

List metadata for build tokens available to the current user without returning their secrets.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers CI Write`, `Workers CI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`listBuildTokens.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`

## Query parameters

- `page` (`listBuildTokens.query.page`; integer, optional) — Page number for pagination
  - minimum: `1` · default: `1`
- `per_page` (`listBuildTokens.query.per_page`; integer, optional) — Number of items per page
  - maximum: `200` · minimum: `1` · default: `50`

## Code samples

### cf CLI

```cf
cf builds tokens list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/tokens \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Build tokens retrieved successfully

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
  "result": [
    {
      "build_token_name": "My Build Token",
      "build_token_uuid": "1c10a4ff-51e0-4299-b6fb-452049829753",
      "cloudflare_token_id": "cf-token-123",
      "owner_type": "user"
    }
  ],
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

- `errors` (`listBuildTokens.response.200.errors`; array of object, required)
  - `message` (`listBuildTokens.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`listBuildTokens.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`listBuildTokens.response.200.messages`; array of string, required)
- `result` (`listBuildTokens.response.200.result`; array of object, required)
  - `build_token_name` (`listBuildTokens.response.200.result.build_token_name`; string, optional)
    - example: `"My Build Token"`
  - `build_token_uuid` (`listBuildTokens.response.200.result.build_token_uuid`; string, optional) — UUID of the build token used when deploying the Worker.
    - format: `uuid`
  - `cloudflare_token_id` (`listBuildTokens.response.200.result.cloudflare_token_id`; string, optional)
    - example: `"cf-token-123"`
  - `owner_type` (`listBuildTokens.response.200.result.owner_type`; string, optional)
    - example: `"user"`
- `success` (`listBuildTokens.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`listBuildTokens.response.200.result_info`; object, optional)
  - `count` (`listBuildTokens.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`listBuildTokens.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`listBuildTokens.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`listBuildTokens.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`listBuildTokens.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`listBuildTokens.response.401.errors`; array of object, required)
  - `message` (`listBuildTokens.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`listBuildTokens.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`listBuildTokens.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`listBuildTokens.response.401.result`; object, required, nullable)
- `success` (`listBuildTokens.response.401.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/tokens/methods/list/index.md
