---
title: "List builds by preview"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List builds by preview

Path: API Reference › Builds › Previews

`GET /accounts/{account_id}/builds/workers/{script_tag}/previews/{preview_id}/builds`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/workers/{script_tag}/previews/{preview_id}/builds`

List the builds of a single Preview with pagination.

Accepted token permissions (at least one required): `Workers CI Write`, `Workers CI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`listBuildsByPreview.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `script_tag` (`listBuildsByPreview.path.script_tag`; string, required) — Script tag of the Worker.
  - example: `"0123456789abcdef0123456789abcdef"`
- `preview_id` (`listBuildsByPreview.path.preview_id`; string, required) — ID of the Preview.
  - example: `"0123456789abcdef0123456789abcdef"`

## Query parameters

- `page` (`listBuildsByPreview.query.page`; integer, optional) — Page number for pagination
  - minimum: `1` · default: `1`
- `per_page` (`listBuildsByPreview.query.per_page`; integer, optional) — Number of items per page
  - maximum: `200` · minimum: `1` · default: `50`

## Code samples

### cf CLI

```cf
cf builds previews list-builds <preview> \
    --worker <worker>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/workers/$SCRIPT_TAG/previews/$PREVIEW_ID/builds \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Builds retrieved successfully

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
      "build_outcome": "success",
      "build_trigger_metadata": {
        "author": "developer@cloudflare.com",
        "branch": "main",
        "build_command": "npm run build",
        "build_token_name": "My Build Token",
        "build_token_uuid": "1c10a4ff-51e0-4299-b6fb-452049829753",
        "build_trigger_source": "push",
        "commit_hash": "abc123def456",
        "commit_message": "Add new feature",
        "deploy_command": "npx wrangler deploy",
        "environment_variables": {
          "property1": "string",
          "property2": "string"
        },
        "provider_account_name": "Cloudflare",
        "provider_type": "github",
        "repo_name": "workers-sdk",
        "root_directory": "/"
      },
      "build_uuid": "11eaf86b-8a22-4b8b-8ac5-7206129f29e7",
      "created_on": "2019-08-24T14:15:22Z",
      "deploy_hook": {
        "deploy_hook_name": "Production Deploy Hook"
      },
      "initializing_on": "2019-08-24T14:15:22Z",
      "modified_on": "2019-08-24T14:15:22Z",
      "preview_url": "https://abc123-my-worker.my-subdomain.workers.dev",
      "pull_request": {
        "closed_on": "2019-08-24T14:15:22Z",
        "created_on": "2019-08-24T14:15:22Z",
        "pull_request_url": "https://github.com/cloudflare/workers-sdk/pull/123"
      },
      "running_on": "2019-08-24T14:15:22Z",
      "status": "running",
      "stopped_on": "2019-08-24T14:15:22Z",
      "trigger": {
        "branch_excludes": [],
        "branch_includes": [
          "main"
        ],
        "build_caching_enabled": false,
        "build_command": "npm run build",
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

- `errors` (`listBuildsByPreview.response.200.errors`; array of object, required)
  - `message` (`listBuildsByPreview.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`listBuildsByPreview.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`listBuildsByPreview.response.200.messages`; array of string, required)
- `result` (`listBuildsByPreview.response.200.result`; array of object, required)
  - `build_outcome` (`listBuildsByPreview.response.200.result.build_outcome`; string, optional, nullable)
    - one of `"success"`, `"fail"`, `"skipped"`, `"cancelled"`, `"terminated"` · example: `"success"`
  - `build_trigger_metadata` (`listBuildsByPreview.response.200.result.build_trigger_metadata`; object, optional)
    - `author` (`listBuildsByPreview.response.200.result.build_trigger_metadata.author`; string, optional)
      - example: `"developer@cloudflare.com"`
    - `branch` (`listBuildsByPreview.response.200.result.build_trigger_metadata.branch`; string, optional) — Git branch name.
      - example: `"main"`
    - `build_command` (`listBuildsByPreview.response.200.result.build_trigger_metadata.build_command`; string, optional) — Command to build the Worker.
      - example: `"npm run build"`
    - `build_token_name` (`listBuildsByPreview.response.200.result.build_trigger_metadata.build_token_name`; string, optional)
      - example: `"My Build Token"`
    - `build_token_uuid` (`listBuildsByPreview.response.200.result.build_trigger_metadata.build_token_uuid`; string, optional) — UUID of the build token used when deploying the Worker.
      - format: `uuid`
    - `build_trigger_source` (`listBuildsByPreview.response.200.result.build_trigger_metadata.build_trigger_source`; string, optional)
      - one of `"push"`, `"pull_request"`, `"manual"`, `"api"` · example: `"push"`
    - `commit_hash` (`listBuildsByPreview.response.200.result.build_trigger_metadata.commit_hash`; string, optional) — Git commit hash
      - example: `"abc123def456"`
    - `commit_message` (`listBuildsByPreview.response.200.result.build_trigger_metadata.commit_message`; string, optional)
      - example: `"Add new feature"`
    - `deploy_command` (`listBuildsByPreview.response.200.result.build_trigger_metadata.deploy_command`; string, optional) — Command to deploy the Worker.
      - example: `"npx wrangler deploy"`
    - `environment_variables` (`listBuildsByPreview.response.200.result.build_trigger_metadata.environment_variables`; map of string, optional)
    - `provider_account_name` (`listBuildsByPreview.response.200.result.build_trigger_metadata.provider_account_name`; string, optional) — Human-readable name of the account or namespace that owns the repository.
      - example: `"Cloudflare"`
    - `provider_type` (`listBuildsByPreview.response.200.result.build_trigger_metadata.provider_type`; string, optional) — Source control provider.
      - one of `"github"`, `"gitlab"`, `"gitlab_internal"`, `"origin"` · example: `"github"`
    - `repo_name` (`listBuildsByPreview.response.200.result.build_trigger_metadata.repo_name`; string, optional) — Human-readable repository name.
      - example: `"workers-sdk"`
    - `root_directory` (`listBuildsByPreview.response.200.result.build_trigger_metadata.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
      - example: `"/"`
  - `build_uuid` (`listBuildsByPreview.response.200.result.build_uuid`; string, optional) — Build UUID.
    - format: `uuid`
  - `created_on` (`listBuildsByPreview.response.200.result.created_on`; string, optional)
    - format: `date-time`
  - `deploy_hook` (`listBuildsByPreview.response.200.result.deploy_hook`; object, optional, nullable)
    - `deploy_hook_name` (`listBuildsByPreview.response.200.result.deploy_hook.deploy_hook_name`; string, optional) — Deploy hook name (1-58 characters).
      - maxLength: `58` · minLength: `1` · example: `"Production Deploy Hook"`
  - `initializing_on` (`listBuildsByPreview.response.200.result.initializing_on`; string, optional, nullable)
    - format: `date-time`
  - `modified_on` (`listBuildsByPreview.response.200.result.modified_on`; string, optional)
    - format: `date-time`
  - `preview_url` (`listBuildsByPreview.response.200.result.preview_url`; string, optional) — URL serving the Worker version this build deployed. Only returned by Get build by UUID, and only once the build has produced a preview artifact.
    - format: `uri` · example: `"https://abc123-my-worker.my-subdomain.workers.dev"`
  - `pull_request` (`listBuildsByPreview.response.200.result.pull_request`; object, optional, nullable)
    - `closed_on` (`listBuildsByPreview.response.200.result.pull_request.closed_on`; string, optional, nullable)
      - format: `date-time`
    - `created_on` (`listBuildsByPreview.response.200.result.pull_request.created_on`; string, optional)
      - format: `date-time`
    - `pull_request_url` (`listBuildsByPreview.response.200.result.pull_request.pull_request_url`; string, optional)
      - format: `uri` · example: `"https://github.com/cloudflare/workers-sdk/pull/123"`
  - `running_on` (`listBuildsByPreview.response.200.result.running_on`; string, optional, nullable)
    - format: `date-time`
  - `status` (`listBuildsByPreview.response.200.result.status`; string, optional)
    - one of `"queued"`, `"initializing"`, `"running"`, `"stopped"` · example: `"running"`
  - `stopped_on` (`listBuildsByPreview.response.200.result.stopped_on`; string, optional, nullable)
    - format: `date-time`
  - `trigger` (`listBuildsByPreview.response.200.result.trigger`; object, optional) — Trigger information without build_token_uuid
    - `branch_excludes` (`listBuildsByPreview.response.200.result.trigger.branch_excludes`; array of string, optional) — Branch patterns that must not start builds.
      - example: `[]`
    - `branch_includes` (`listBuildsByPreview.response.200.result.trigger.branch_includes`; array of string, optional) — Branch patterns that can start builds.
      - example: `["main"]`
    - `build_caching_enabled` (`listBuildsByPreview.response.200.result.trigger.build_caching_enabled`; boolean, optional) — Whether builds reuse cached dependencies and build artifacts.
      - default: `false` · example: `false`
    - `build_command` (`listBuildsByPreview.response.200.result.trigger.build_command`; string, optional) — Command to build the Worker.
      - example: `"npm run build"`
    - `created_on` (`listBuildsByPreview.response.200.result.trigger.created_on`; string, optional)
      - format: `date-time`
    - `deleted_on` (`listBuildsByPreview.response.200.result.trigger.deleted_on`; string, optional, nullable)
      - format: `date-time`
    - `deploy_command` (`listBuildsByPreview.response.200.result.trigger.deploy_command`; string, optional) — Command to deploy the Worker.
      - example: `"npx wrangler deploy"`
    - `external_script_id` (`listBuildsByPreview.response.200.result.trigger.external_script_id`; string, optional) — System-generated tag of the Worker. This is not the Worker name.
      - example: `"0123456789abcdef0123456789abcdef"`
    - `modified_on` (`listBuildsByPreview.response.200.result.trigger.modified_on`; string, optional)
      - format: `date-time`
    - `path_excludes` (`listBuildsByPreview.response.200.result.trigger.path_excludes`; array of string, optional) — Path patterns that must not start builds.
      - example: `["*.md"]`
    - `path_includes` (`listBuildsByPreview.response.200.result.trigger.path_includes`; array of string, optional) — Path patterns that can start builds.
      - default: `["*"]` · example: `["*"]`
    - `repo_connection` (`listBuildsByPreview.response.200.result.trigger.repo_connection`; object, optional)
      - `created_on` (`listBuildsByPreview.response.200.result.trigger.repo_connection.created_on`; string, optional)
        - format: `date-time`
      - `deleted_on` (`listBuildsByPreview.response.200.result.trigger.repo_connection.deleted_on`; string, optional, nullable)
        - format: `date-time`
      - `modified_on` (`listBuildsByPreview.response.200.result.trigger.repo_connection.modified_on`; string, optional)
        - format: `date-time`
      - `provider_account_id` (`listBuildsByPreview.response.200.result.trigger.repo_connection.provider_account_id`; string, optional) — Provider-specific identifier of the account or namespace that owns the repository.
        - example: `"cloudflare"`
      - `provider_account_name` (`listBuildsByPreview.response.200.result.trigger.repo_connection.provider_account_name`; string, optional) — Human-readable name of the account or namespace that owns the repository.
        - example: `"Cloudflare"`
      - `provider_type` (`listBuildsByPreview.response.200.result.trigger.repo_connection.provider_type`; string, optional) — Source control provider.
        - one of `"github"`, `"gitlab"`, `"gitlab_internal"`, `"origin"` · example: `"github"`
      - `repo_connection_uuid` (`listBuildsByPreview.response.200.result.trigger.repo_connection.repo_connection_uuid`; string, optional) — Repository connection UUID.
        - format: `uuid`
      - `repo_id` (`listBuildsByPreview.response.200.result.trigger.repo_connection.repo_id`; string, optional) — Provider-specific repository identifier.
        - example: `"workers-sdk"`
      - `repo_name` (`listBuildsByPreview.response.200.result.trigger.repo_connection.repo_name`; string, optional) — Human-readable repository name.
        - example: `"workers-sdk"`
    - `root_directory` (`listBuildsByPreview.response.200.result.trigger.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
      - example: `"/"`
    - `trigger_name` (`listBuildsByPreview.response.200.result.trigger.trigger_name`; string, optional) — Human-readable name of the build trigger.
      - example: `"Production Deploy"`
    - `trigger_uuid` (`listBuildsByPreview.response.200.result.trigger.trigger_uuid`; string, optional) — Trigger UUID.
      - format: `uuid`
- `success` (`listBuildsByPreview.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`listBuildsByPreview.response.200.result_info`; object, optional)
  - `count` (`listBuildsByPreview.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`listBuildsByPreview.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`listBuildsByPreview.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`listBuildsByPreview.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`listBuildsByPreview.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`listBuildsByPreview.response.401.errors`; array of object, required)
  - `message` (`listBuildsByPreview.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`listBuildsByPreview.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`listBuildsByPreview.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`listBuildsByPreview.response.401.result`; object, required, nullable)
- `success` (`listBuildsByPreview.response.401.success`; boolean, required)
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

- `errors` (`listBuildsByPreview.response.404.errors`; array of object, required)
  - `message` (`listBuildsByPreview.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`listBuildsByPreview.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`listBuildsByPreview.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`listBuildsByPreview.response.404.result`; object, required, nullable)
- `success` (`listBuildsByPreview.response.404.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/previews/methods/list-builds/index.md
