---
title: "List deploy hooks"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List deploy hooks

Path: API Reference › Builds › Deploy Hooks

`GET /accounts/{account_id}/builds/workers/{script_name}/deploy_hooks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/workers/{script_name}/deploy_hooks`

List the branch-specific deploy hooks configured for a Worker.

Accepted token permissions (at least one required): `Workers CI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`listDeployHooks.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `script_name` (`listDeployHooks.path.script_name`; string, required) — Name or script tag of the Worker.
  - example: `"my-worker"`

## Code samples

### cf CLI

```cf
cf builds deploy-hooks list \
    --worker <worker>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/workers/$SCRIPT_NAME/deploy_hooks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Deploy hooks retrieved successfully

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
      "branch": "main",
      "created_on": "2019-08-24T14:15:22Z",
      "deploy_hook_name": "Production Deploy Hook",
      "deploy_hook_uuid": "5fb1d3f2-b779-483a-a774-84bbe9b47d0b",
      "external_script_id": "0123456789abcdef0123456789abcdef",
      "latest_build": {
        "created_on": "2019-08-24T14:15:22Z"
      },
      "modified_on": "2019-08-24T14:15:22Z"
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

- `errors` (`listDeployHooks.response.200.errors`; array of object, required)
  - `message` (`listDeployHooks.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`listDeployHooks.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`listDeployHooks.response.200.messages`; array of string, required)
- `result` (`listDeployHooks.response.200.result`; array of object, required)
  - `branch` (`listDeployHooks.response.200.result.branch`; string, optional) — Git branch name.
    - example: `"main"`
  - `created_on` (`listDeployHooks.response.200.result.created_on`; string, optional)
    - format: `date-time`
  - `deploy_hook_name` (`listDeployHooks.response.200.result.deploy_hook_name`; string, optional) — Deploy hook name (1-58 characters).
    - maxLength: `58` · minLength: `1` · example: `"Production Deploy Hook"`
  - `deploy_hook_uuid` (`listDeployHooks.response.200.result.deploy_hook_uuid`; string, optional) — Deploy hook UUID.
    - format: `uuid`
  - `external_script_id` (`listDeployHooks.response.200.result.external_script_id`; string, optional) — System-generated tag of the Worker. This is not the Worker name.
    - example: `"0123456789abcdef0123456789abcdef"`
  - `latest_build` (`listDeployHooks.response.200.result.latest_build`; object, optional, nullable)
    - `created_on` (`listDeployHooks.response.200.result.latest_build.created_on`; string, optional)
      - format: `date-time`
  - `modified_on` (`listDeployHooks.response.200.result.modified_on`; string, optional)
    - format: `date-time`
- `success` (`listDeployHooks.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`listDeployHooks.response.200.result_info`; object, optional)
  - `count` (`listDeployHooks.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`listDeployHooks.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`listDeployHooks.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`listDeployHooks.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`listDeployHooks.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`listDeployHooks.response.401.errors`; array of object, required)
  - `message` (`listDeployHooks.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`listDeployHooks.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`listDeployHooks.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`listDeployHooks.response.401.result`; object, required, nullable)
- `success` (`listDeployHooks.response.401.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/deploy-hooks/methods/list/index.md
