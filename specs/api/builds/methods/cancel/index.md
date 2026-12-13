---
title: "Cancel a Workers build"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Cancel a Workers build

Path: API Reference › Builds

`PUT /accounts/{account_id}/builds/builds/{build_uuid}/cancel`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/builds/{build_uuid}/cancel`

Cancel a queued or running build.

Accepted token permissions (at least one required): `Workers CI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cancelBuildByUuid.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `build_uuid` (`cancelBuildByUuid.path.build_uuid`; string, required) — UUID of the build, as returned by builds list.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf builds cancel <build-uuid>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/builds/$BUILD_UUID/cancel \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Build canceled successfully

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
    "build_outcome": "success",
    "build_uuid": "11eaf86b-8a22-4b8b-8ac5-7206129f29e7",
    "stopped_on": "2019-08-24T14:15:22Z"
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

- `errors` (`cancelBuildByUuid.response.200.errors`; array of object, required)
  - `message` (`cancelBuildByUuid.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`cancelBuildByUuid.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`cancelBuildByUuid.response.200.messages`; array of string, required)
- `result` (`cancelBuildByUuid.response.200.result`; object, required)
  - `build_outcome` (`cancelBuildByUuid.response.200.result.build_outcome`; string, optional)
    - one of `"success"`, `"fail"`, `"skipped"`, `"cancelled"`, `"terminated"` · example: `"success"`
  - `build_uuid` (`cancelBuildByUuid.response.200.result.build_uuid`; string, optional) — Build UUID.
    - format: `uuid`
  - `stopped_on` (`cancelBuildByUuid.response.200.result.stopped_on`; string, optional, nullable)
    - format: `date-time`
- `success` (`cancelBuildByUuid.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`cancelBuildByUuid.response.200.result_info`; object, optional)
  - `count` (`cancelBuildByUuid.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`cancelBuildByUuid.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`cancelBuildByUuid.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`cancelBuildByUuid.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`cancelBuildByUuid.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`cancelBuildByUuid.response.401.errors`; array of object, required)
  - `message` (`cancelBuildByUuid.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`cancelBuildByUuid.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`cancelBuildByUuid.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`cancelBuildByUuid.response.401.result`; object, required, nullable)
- `success` (`cancelBuildByUuid.response.401.success`; boolean, required)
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

- `errors` (`cancelBuildByUuid.response.404.errors`; array of object, required)
  - `message` (`cancelBuildByUuid.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`cancelBuildByUuid.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`cancelBuildByUuid.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`cancelBuildByUuid.response.404.result`; object, required, nullable)
- `success` (`cancelBuildByUuid.response.404.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/methods/cancel/index.md
