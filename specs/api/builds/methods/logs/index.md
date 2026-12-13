---
title: "Get Workers build logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Workers build logs

Path: API Reference › Builds

`GET /accounts/{account_id}/builds/builds/{build_uuid}/logs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/builds/{build_uuid}/logs`

Retrieve cursor-paginated log lines for a build UUID.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers CI Write`, `Workers CI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getBuildLogs.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `build_uuid` (`getBuildLogs.path.build_uuid`; string, required) — UUID of the build, as returned by builds list.
  - format: `uuid`

## Query parameters

- `cursor` (`getBuildLogs.query.cursor`; string, optional) — Pagination cursor for log retrieval.
  - example: `"eyJsaW5lIjoxMDAsInRpbWVzdGFtcCI6MTYzNjQ3MjQwMH0"`

## Code samples

### cf CLI

```cf
cf builds logs <build-uuid>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/builds/$BUILD_UUID/logs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Build logs retrieved successfully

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
    "cursor": "eyJsaW5lIjoxMDAsInRpbWVzdGFtcCI6MTYzNjQ3MjQwMH0",
    "lines": [
      [
        1636472400,
        1636472400
      ]
    ],
    "truncated": false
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

- `errors` (`getBuildLogs.response.200.errors`; array of object, required)
  - `message` (`getBuildLogs.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`getBuildLogs.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`getBuildLogs.response.200.messages`; array of string, required)
- `result` (`getBuildLogs.response.200.result`; object, required)
  - `cursor` (`getBuildLogs.response.200.result.cursor`; string, optional) — Pagination cursor for log retrieval.
    - example: `"eyJsaW5lIjoxMDAsInRpbWVzdGFtcCI6MTYzNjQ3MjQwMH0"`
  - `lines` (`getBuildLogs.response.200.result.lines`; array of array\<any of\>, optional)
  - `truncated` (`getBuildLogs.response.200.result.truncated`; boolean, optional)
    - example: `false`
- `success` (`getBuildLogs.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`getBuildLogs.response.200.result_info`; object, optional)
  - `count` (`getBuildLogs.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`getBuildLogs.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`getBuildLogs.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`getBuildLogs.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`getBuildLogs.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`getBuildLogs.response.401.errors`; array of object, required)
  - `message` (`getBuildLogs.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`getBuildLogs.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`getBuildLogs.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`getBuildLogs.response.401.result`; object, required, nullable)
- `success` (`getBuildLogs.response.401.success`; boolean, required)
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

- `errors` (`getBuildLogs.response.404.errors`; array of object, required)
  - `message` (`getBuildLogs.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`getBuildLogs.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`getBuildLogs.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`getBuildLogs.response.404.result`; object, required, nullable)
- `success` (`getBuildLogs.response.404.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/methods/logs/index.md
