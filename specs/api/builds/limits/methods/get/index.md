---
title: "Get build-minute availability"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get build-minute availability

Path: API Reference › Builds › Limits

`GET /accounts/{account_id}/builds/account/limits`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/account/limits`

Return whether the account's build-minute allowance is exhausted and when it refreshes.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers CI Write`, `Workers CI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getAccountLimits.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`

## Code samples

### cf CLI

```cf
cf builds limits get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/account/limits \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Account limits retrieved successfully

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
    "build_minutes_refresh_on": "2019-08-24T14:15:22Z",
    "has_reached_build_minutes_limit": true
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

- `errors` (`getAccountLimits.response.200.errors`; array of object, required)
  - `message` (`getAccountLimits.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`getAccountLimits.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`getAccountLimits.response.200.messages`; array of string, required)
- `result` (`getAccountLimits.response.200.result`; object, required)
  - `build_minutes_refresh_on` (`getAccountLimits.response.200.result.build_minutes_refresh_on`; string, optional, nullable) — When build minutes will refresh (only for non-paid plans)
    - format: `date-time`
  - `has_reached_build_minutes_limit` (`getAccountLimits.response.200.result.has_reached_build_minutes_limit`; boolean, optional, nullable) — Whether build minutes limit has been reached (only for non-paid plans)
- `success` (`getAccountLimits.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`getAccountLimits.response.200.result_info`; object, optional)
  - `count` (`getAccountLimits.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`getAccountLimits.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`getAccountLimits.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`getAccountLimits.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`getAccountLimits.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`getAccountLimits.response.401.errors`; array of object, required)
  - `message` (`getAccountLimits.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`getAccountLimits.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`getAccountLimits.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`getAccountLimits.response.401.result`; object, required, nullable)
- `success` (`getAccountLimits.response.401.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/limits/methods/get/index.md
