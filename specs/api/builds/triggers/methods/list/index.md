---
title: "List triggers for a Worker"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List triggers for a Worker

Path: API Reference › Builds › Triggers

`GET /accounts/{account_id}/builds/workers/{external_script_id}/triggers`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/workers/{external_script_id}/triggers`

List trigger UUIDs and build settings associated with a Worker tag.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers CI Write`, `Workers CI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`listTriggersByScript.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `external_script_id` (`listTriggersByScript.path.external_script_id`; string, required) — System-generated tag of the Worker. This is not the Worker name.
  - example: `"0123456789abcdef0123456789abcdef"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/workers/$EXTERNAL_SCRIPT_ID/triggers \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Triggers retrieved successfully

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
      "branch_excludes": [],
      "branch_includes": [
        "main"
      ],
      "build_caching_enabled": false,
      "build_command": "npm run build",
      "build_token_name": "My Build Token",
      "build_token_uuid": "1c10a4ff-51e0-4299-b6fb-452049829753",
      "created_on": "2019-08-24T14:15:22Z",
      "deleted_on": "2019-08-24T14:15:22Z",
      "deploy_command": "npx wrangler deploy",
      "external_script_id": "0123456789abcdef0123456789abcdef",
      "modified_on": "2019-08-24T14:15:22Z",
      "path_excludes": [
        "*.md"
      ],
      "path_includes": [
        "*"
      ],
      "repo_connection": {
        "created_on": "2019-08-24T14:15:22Z",
        "deleted_on": "2019-08-24T14:15:22Z",
        "modified_on": "2019-08-24T14:15:22Z",
        "provider_account_id": "cloudflare",
        "provider_account_name": "Cloudflare",
        "provider_type": "github",
        "repo_connection_uuid": "3e91dabe-018c-429a-ba79-c4ceca141aaf",
        "repo_id": "workers-sdk",
        "repo_name": "workers-sdk"
      },
      "root_directory": "/",
      "trigger_name": "Production Deploy",
      "trigger_uuid": "43e2987b-434b-472d-969b-3472dba75b7d"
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

- `errors` (`listTriggersByScript.response.200.errors`; array of object, required)
  - `message` (`listTriggersByScript.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`listTriggersByScript.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`listTriggersByScript.response.200.messages`; array of string, required)
- `result` (`listTriggersByScript.response.200.result`; array of object, required)
  - `branch_excludes` (`listTriggersByScript.response.200.result.branch_excludes`; array of string, optional) — Branch patterns that must not start builds.
    - example: `[]`
  - `branch_includes` (`listTriggersByScript.response.200.result.branch_includes`; array of string, optional) — Branch patterns that can start builds.
    - example: `["main"]`
  - `build_caching_enabled` (`listTriggersByScript.response.200.result.build_caching_enabled`; boolean, optional) — Whether builds reuse cached dependencies and build artifacts.
    - default: `false` · example: `false`
  - `build_command` (`listTriggersByScript.response.200.result.build_command`; string, optional) — Command to build the Worker.
    - example: `"npm run build"`
  - `build_token_name` (`listTriggersByScript.response.200.result.build_token_name`; string, optional)
    - example: `"My Build Token"`
  - `build_token_uuid` (`listTriggersByScript.response.200.result.build_token_uuid`; string, optional) — UUID of the build token used when deploying the Worker.
    - format: `uuid`
  - `created_on` (`listTriggersByScript.response.200.result.created_on`; string, optional)
    - format: `date-time`
  - `deleted_on` (`listTriggersByScript.response.200.result.deleted_on`; string, optional, nullable)
    - format: `date-time`
  - `deploy_command` (`listTriggersByScript.response.200.result.deploy_command`; string, optional) — Command to deploy the Worker.
    - example: `"npx wrangler deploy"`
  - `external_script_id` (`listTriggersByScript.response.200.result.external_script_id`; string, optional) — System-generated tag of the Worker. This is not the Worker name.
    - example: `"0123456789abcdef0123456789abcdef"`
  - `modified_on` (`listTriggersByScript.response.200.result.modified_on`; string, optional)
    - format: `date-time`
  - `path_excludes` (`listTriggersByScript.response.200.result.path_excludes`; array of string, optional) — Path patterns that must not start builds.
    - example: `["*.md"]`
  - `path_includes` (`listTriggersByScript.response.200.result.path_includes`; array of string, optional) — Path patterns that can start builds.
    - default: `["*"]` · example: `["*"]`
  - `repo_connection` (`listTriggersByScript.response.200.result.repo_connection`; object, optional)
    - `created_on` (`listTriggersByScript.response.200.result.repo_connection.created_on`; string, optional)
      - format: `date-time`
    - `deleted_on` (`listTriggersByScript.response.200.result.repo_connection.deleted_on`; string, optional, nullable)
      - format: `date-time`
    - `modified_on` (`listTriggersByScript.response.200.result.repo_connection.modified_on`; string, optional)
      - format: `date-time`
    - `provider_account_id` (`listTriggersByScript.response.200.result.repo_connection.provider_account_id`; string, optional) — Provider-specific identifier of the account or namespace that owns the repository.
      - example: `"cloudflare"`
    - `provider_account_name` (`listTriggersByScript.response.200.result.repo_connection.provider_account_name`; string, optional) — Human-readable name of the account or namespace that owns the repository.
      - example: `"Cloudflare"`
    - `provider_type` (`listTriggersByScript.response.200.result.repo_connection.provider_type`; string, optional) — Source control provider.
      - one of `"github"`, `"gitlab"`, `"gitlab_internal"`, `"origin"` · example: `"github"`
    - `repo_connection_uuid` (`listTriggersByScript.response.200.result.repo_connection.repo_connection_uuid`; string, optional) — Repository connection UUID.
      - format: `uuid`
    - `repo_id` (`listTriggersByScript.response.200.result.repo_connection.repo_id`; string, optional) — Provider-specific repository identifier.
      - example: `"workers-sdk"`
    - `repo_name` (`listTriggersByScript.response.200.result.repo_connection.repo_name`; string, optional) — Human-readable repository name.
      - example: `"workers-sdk"`
  - `root_directory` (`listTriggersByScript.response.200.result.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
    - example: `"/"`
  - `trigger_name` (`listTriggersByScript.response.200.result.trigger_name`; string, optional) — Human-readable name of the build trigger.
    - example: `"Production Deploy"`
  - `trigger_uuid` (`listTriggersByScript.response.200.result.trigger_uuid`; string, optional) — Trigger UUID.
    - format: `uuid`
- `success` (`listTriggersByScript.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`listTriggersByScript.response.200.result_info`; object, optional)
  - `count` (`listTriggersByScript.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`listTriggersByScript.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`listTriggersByScript.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`listTriggersByScript.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`listTriggersByScript.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`listTriggersByScript.response.401.errors`; array of object, required)
  - `message` (`listTriggersByScript.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`listTriggersByScript.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`listTriggersByScript.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`listTriggersByScript.response.401.result`; object, required, nullable)
- `success` (`listTriggersByScript.response.401.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/triggers/methods/list/index.md
