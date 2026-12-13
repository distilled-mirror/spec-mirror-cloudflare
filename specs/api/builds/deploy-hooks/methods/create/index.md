---
title: "Create a deploy hook"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a deploy hook

Path: API Reference › Builds › Deploy Hooks

`POST /accounts/{account_id}/builds/workers/{script_name}/deploy_hooks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/workers/{script_name}/deploy_hooks`

Create an HTTP hook that starts a build for a selected Worker branch.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`createDeployHook.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `script_name` (`createDeployHook.path.script_name`; string, required) — Name or script tag of the Worker.
  - example: `"my-worker"`

## Request body

_Required._

- `branch` (`createDeployHook.branch`; string, required) — Git branch name.
  - example: `"main"`
- `deploy_hook_name` (`createDeployHook.deploy_hook_name`; string, required) — Deploy hook name (1-58 characters).
  - maxLength: `58` · minLength: `1` · example: `"Production Deploy Hook"`

## Example request

```json
{
  "branch": "main",
  "deploy_hook_name": "Production Deploy Hook"
}
```

## Code samples

### cf CLI

```cf
cf builds deploy-hooks create <worker> \
    --branch <branch> \
    --deploy-hook-name <deploy-hook-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/workers/$SCRIPT_NAME/deploy_hooks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"branch":"main","deploy_hook_name":"Production Deploy Hook"}'
```

## Responses

### 200

Deploy hook created successfully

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

- `errors` (`createDeployHook.response.200.errors`; array of object, required)
  - `message` (`createDeployHook.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`createDeployHook.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`createDeployHook.response.200.messages`; array of string, required)
- `result` (`createDeployHook.response.200.result`; object, required)
  - `branch` (`createDeployHook.response.200.result.branch`; string, optional) — Git branch name.
    - example: `"main"`
  - `created_on` (`createDeployHook.response.200.result.created_on`; string, optional)
    - format: `date-time`
  - `deploy_hook_name` (`createDeployHook.response.200.result.deploy_hook_name`; string, optional) — Deploy hook name (1-58 characters).
    - maxLength: `58` · minLength: `1` · example: `"Production Deploy Hook"`
  - `deploy_hook_uuid` (`createDeployHook.response.200.result.deploy_hook_uuid`; string, optional) — Deploy hook UUID.
    - format: `uuid`
  - `external_script_id` (`createDeployHook.response.200.result.external_script_id`; string, optional) — System-generated tag of the Worker. This is not the Worker name.
    - example: `"0123456789abcdef0123456789abcdef"`
  - `modified_on` (`createDeployHook.response.200.result.modified_on`; string, optional)
    - format: `date-time`
- `success` (`createDeployHook.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`createDeployHook.response.200.result_info`; object, optional)
  - `count` (`createDeployHook.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`createDeployHook.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`createDeployHook.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`createDeployHook.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`createDeployHook.response.200.result_info.total_pages`; integer, optional)
    - example: `3`

### 400

Invalid request

#### Example

```json
{
  "errors": [
    {
      "code": 12002,
      "message": "Invalid request body"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`createDeployHook.response.400.errors`; array of object, required)
  - `message` (`createDeployHook.response.400.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`createDeployHook.response.400.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`createDeployHook.response.400.messages`; array of string, required)
  - example: `[]`
- `result` (`createDeployHook.response.400.result`; object, required, nullable)
- `success` (`createDeployHook.response.400.success`; boolean, required)
  - example: `false`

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

- `errors` (`createDeployHook.response.401.errors`; array of object, required)
  - `message` (`createDeployHook.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`createDeployHook.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`createDeployHook.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`createDeployHook.response.401.result`; object, required, nullable)
- `success` (`createDeployHook.response.401.success`; boolean, required)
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

- `errors` (`createDeployHook.response.404.errors`; array of object, required)
  - `message` (`createDeployHook.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`createDeployHook.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`createDeployHook.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`createDeployHook.response.404.result`; object, required, nullable)
- `success` (`createDeployHook.response.404.success`; boolean, required)
  - example: `false`

### 409

Conflict - duplicate resource

#### Example

```json
{
  "errors": [
    {
      "code": 12049,
      "message": "Resource already exists"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`createDeployHook.response.409.errors`; array of object, required)
  - `message` (`createDeployHook.response.409.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`createDeployHook.response.409.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`createDeployHook.response.409.messages`; array of string, required)
  - example: `[]`
- `result` (`createDeployHook.response.409.result`; object, required, nullable)
- `success` (`createDeployHook.response.409.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/deploy-hooks/methods/create/index.md
