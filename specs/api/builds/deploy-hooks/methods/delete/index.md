---
title: "Delete a deploy hook"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a deploy hook

Path: API Reference › Builds › Deploy Hooks

`DELETE /accounts/{account_id}/builds/workers/{script_name}/deploy_hooks/{deploy_hook_uuid}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/workers/{script_name}/deploy_hooks/{deploy_hook_uuid}`

Delete a deploy hook so its UUID can no longer start builds.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteDeployHook.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `script_name` (`deleteDeployHook.path.script_name`; string, required) — Name or script tag of the Worker.
  - example: `"my-worker"`
- `deploy_hook_uuid` (`deleteDeployHook.path.deploy_hook_uuid`; string, required) — UUID of the deploy hook, as returned by deploy-hooks list.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf builds deploy-hooks delete <deploy-hook-uuid> \
    --worker <worker>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/workers/$SCRIPT_NAME/deploy_hooks/$DEPLOY_HOOK_UUID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Deploy hook deleted successfully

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
    "branch": "main",
    "created_on": "2019-08-24T14:15:22Z",
    "deploy_hook_name": "Production Deploy Hook",
    "deploy_hook_uuid": "5fb1d3f2-b779-483a-a774-84bbe9b47d0b",
    "external_script_id": "0123456789abcdef0123456789abcdef",
    "modified_on": "2019-08-24T14:15:22Z"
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

- `errors` (`deleteDeployHook.response.200.errors`; array of object, required)
  - `message` (`deleteDeployHook.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`deleteDeployHook.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`deleteDeployHook.response.200.messages`; array of string, required)
- `result` (`deleteDeployHook.response.200.result`; object, required)
  - `branch` (`deleteDeployHook.response.200.result.branch`; string, optional) — Git branch name.
    - example: `"main"`
  - `created_on` (`deleteDeployHook.response.200.result.created_on`; string, optional)
    - format: `date-time`
  - `deploy_hook_name` (`deleteDeployHook.response.200.result.deploy_hook_name`; string, optional) — Deploy hook name (1-58 characters).
    - maxLength: `58` · minLength: `1` · example: `"Production Deploy Hook"`
  - `deploy_hook_uuid` (`deleteDeployHook.response.200.result.deploy_hook_uuid`; string, optional) — Deploy hook UUID.
    - format: `uuid`
  - `external_script_id` (`deleteDeployHook.response.200.result.external_script_id`; string, optional) — System-generated tag of the Worker. This is not the Worker name.
    - example: `"0123456789abcdef0123456789abcdef"`
  - `modified_on` (`deleteDeployHook.response.200.result.modified_on`; string, optional)
    - format: `date-time`
- `success` (`deleteDeployHook.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`deleteDeployHook.response.200.result_info`; object, optional)
  - `count` (`deleteDeployHook.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`deleteDeployHook.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`deleteDeployHook.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`deleteDeployHook.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`deleteDeployHook.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`deleteDeployHook.response.401.errors`; array of object, required)
  - `message` (`deleteDeployHook.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`deleteDeployHook.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`deleteDeployHook.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`deleteDeployHook.response.401.result`; object, required, nullable)
- `success` (`deleteDeployHook.response.401.success`; boolean, required)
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

- `errors` (`deleteDeployHook.response.404.errors`; array of object, required)
  - `message` (`deleteDeployHook.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`deleteDeployHook.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`deleteDeployHook.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`deleteDeployHook.response.404.result`; object, required, nullable)
- `success` (`deleteDeployHook.response.404.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/deploy-hooks/methods/delete/index.md
