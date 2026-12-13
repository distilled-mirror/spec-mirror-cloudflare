---
title: "Trigger deploy hook"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Trigger deploy hook

Path: API Reference › Builds › Deploy Hooks

`POST /workers/builds/deploy_hooks/{deploy_hook_uuid}`

URL: `https://api.cloudflare.com/client/v4/workers/builds/deploy_hooks/{deploy_hook_uuid}`

Trigger a build using a deploy hook. This endpoint does not require authentication - the deploy_hook_uuid acts as a secret token.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- 

## Path parameters

- `deploy_hook_uuid` (`triggerDeployHook.path.deploy_hook_uuid`; string, required) — UUID of the deploy hook, as returned by deploy-hooks list.
  - format: `uuid`

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/workers/builds/deploy_hooks/$DEPLOY_HOOK_UUID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Build triggered successfully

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
    "already_exists": false,
    "build_uuid": "11eaf86b-8a22-4b8b-8ac5-7206129f29e7",
    "created_on": "2019-08-24T14:15:22Z",
    "status": "running"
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

- `errors` (`triggerDeployHook.response.200.errors`; array of object, required)
  - `message` (`triggerDeployHook.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`triggerDeployHook.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`triggerDeployHook.response.200.messages`; array of string, required)
- `result` (`triggerDeployHook.response.200.result`; object, required)
  - `already_exists` (`triggerDeployHook.response.200.result.already_exists`; boolean, optional) — True if a pending build already exists for this branch
    - example: `false`
  - `build_uuid` (`triggerDeployHook.response.200.result.build_uuid`; string, optional) — Build UUID.
    - format: `uuid`
  - `created_on` (`triggerDeployHook.response.200.result.created_on`; string, optional)
    - format: `date-time`
  - `status` (`triggerDeployHook.response.200.result.status`; string, optional)
    - one of `"queued"`, `"initializing"`, `"running"`, `"stopped"` · example: `"running"`
- `success` (`triggerDeployHook.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`triggerDeployHook.response.200.result_info`; object, optional)
  - `count` (`triggerDeployHook.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`triggerDeployHook.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`triggerDeployHook.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`triggerDeployHook.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`triggerDeployHook.response.200.result_info.total_pages`; integer, optional)
    - example: `3`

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

- `errors` (`triggerDeployHook.response.404.errors`; array of object, required)
  - `message` (`triggerDeployHook.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`triggerDeployHook.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`triggerDeployHook.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`triggerDeployHook.response.404.result`; object, required, nullable)
- `success` (`triggerDeployHook.response.404.success`; boolean, required)
  - example: `false`

### 429

Rate limit exceeded

#### Example

```json
{
  "errors": [
    {
      "code": 12051,
      "message": "Rate limit exceeded"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`triggerDeployHook.response.429.errors`; array of object, required)
  - `message` (`triggerDeployHook.response.429.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`triggerDeployHook.response.429.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`triggerDeployHook.response.429.messages`; array of string, required)
  - example: `[]`
- `result` (`triggerDeployHook.response.429.result`; object, required, nullable)
- `success` (`triggerDeployHook.response.429.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/deploy-hooks/methods/trigger/index.md
