---
title: "Purge a Worker's build cache"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Purge a Worker's build cache

Path: API Reference › Builds › Workers

`POST /accounts/{account_id}/builds/workers/{script_tag}/purge_build_cache`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/workers/{script_tag}/purge_build_cache`

Delete cached dependencies and build artifacts for a Worker's production and Preview builds.

Accepted token permissions (at least one required): `Workers CI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`purgeWorkerBuildCache.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `script_tag` (`purgeWorkerBuildCache.path.script_tag`; string, required) — Script tag of the Worker.
  - example: `"0123456789abcdef0123456789abcdef"`

## Code samples

### cf CLI

```cf
cf builds workers purge-cache <worker>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/workers/$SCRIPT_TAG/purge_build_cache \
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

- `errors` (`purgeWorkerBuildCache.response.200.errors`; array of object, required)
  - `message` (`purgeWorkerBuildCache.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`purgeWorkerBuildCache.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`purgeWorkerBuildCache.response.200.messages`; array of string, required)
- `result` (`purgeWorkerBuildCache.response.200.result`; one of, required)
  - one of the following: `object`, `array<object>`
- `success` (`purgeWorkerBuildCache.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`purgeWorkerBuildCache.response.200.result_info`; object, optional)
  - `count` (`purgeWorkerBuildCache.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`purgeWorkerBuildCache.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`purgeWorkerBuildCache.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`purgeWorkerBuildCache.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`purgeWorkerBuildCache.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`purgeWorkerBuildCache.response.401.errors`; array of object, required)
  - `message` (`purgeWorkerBuildCache.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`purgeWorkerBuildCache.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`purgeWorkerBuildCache.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`purgeWorkerBuildCache.response.401.result`; object, required, nullable)
- `success` (`purgeWorkerBuildCache.response.401.success`; boolean, required)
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

- `errors` (`purgeWorkerBuildCache.response.404.errors`; array of object, required)
  - `message` (`purgeWorkerBuildCache.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`purgeWorkerBuildCache.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`purgeWorkerBuildCache.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`purgeWorkerBuildCache.response.404.result`; object, required, nullable)
- `success` (`purgeWorkerBuildCache.response.404.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/workers/methods/purge-cache/index.md
