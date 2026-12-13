---
title: "List previews"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List previews

Path: API Reference › Builds › Previews

`GET /accounts/{account_id}/builds/workers/{script_tag}/previews`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/workers/{script_tag}/previews`

List the Previews of a Worker with pagination.

Accepted token permissions (at least one required): `Workers CI Write`, `Workers CI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`listWorkerPreviews.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `script_tag` (`listWorkerPreviews.path.script_tag`; string, required) — Script tag of the Worker.
  - example: `"0123456789abcdef0123456789abcdef"`

## Query parameters

- `page` (`listWorkerPreviews.query.page`; integer, optional) — Page number for pagination
  - minimum: `1` · default: `1`
- `per_page` (`listWorkerPreviews.query.per_page`; integer, optional) — Number of items per page
  - maximum: `200` · minimum: `1` · default: `50`

## Code samples

### cf CLI

```cf
cf builds previews list \
    --worker <worker>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/workers/$SCRIPT_TAG/previews \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Previews retrieved successfully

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
      "auto_build": true,
      "auto_delete": true,
      "branch": "main",
      "preview_id": "0123456789abcdef0123456789abcdef"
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

- `errors` (`listWorkerPreviews.response.200.errors`; array of object, required)
  - `message` (`listWorkerPreviews.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`listWorkerPreviews.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`listWorkerPreviews.response.200.messages`; array of string, required)
- `result` (`listWorkerPreviews.response.200.result`; array of object, required)
  - `auto_build` (`listWorkerPreviews.response.200.result.auto_build`; boolean, optional) — Whether pushes to the git branch build this Preview. Deploy hooks, manual builds, and retries run regardless of this setting.
    - example: `true`
  - `auto_delete` (`listWorkerPreviews.response.200.result.auto_delete`; boolean, optional) — Whether deleting the git branch also deletes this Preview.
    - example: `true`
  - `branch` (`listWorkerPreviews.response.200.result.branch`; string, optional) — Git branch name.
    - example: `"main"`
  - `preview_id` (`listWorkerPreviews.response.200.result.preview_id`; string, optional) — System-generated tag of the Worker. This is not the Worker name.
    - example: `"0123456789abcdef0123456789abcdef"`
- `success` (`listWorkerPreviews.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`listWorkerPreviews.response.200.result_info`; object, optional)
  - `count` (`listWorkerPreviews.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`listWorkerPreviews.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`listWorkerPreviews.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`listWorkerPreviews.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`listWorkerPreviews.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`listWorkerPreviews.response.401.errors`; array of object, required)
  - `message` (`listWorkerPreviews.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`listWorkerPreviews.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`listWorkerPreviews.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`listWorkerPreviews.response.401.result`; object, required, nullable)
- `success` (`listWorkerPreviews.response.401.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/previews/methods/list/index.md
