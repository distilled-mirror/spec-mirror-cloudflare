---
title: "Retry a Worker build"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retry a Worker build

Path: API Reference › Builds

`POST /accounts/{account_id}/builds/workers/{script_tag}/builds/{build_uuid}/retry`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/workers/{script_tag}/builds/{build_uuid}/retry`

Start a new build from the branch and commit of a stopped build.

Accepted token permissions (at least one required): `Workers CI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`retryWorkerBuild.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `script_tag` (`retryWorkerBuild.path.script_tag`; string, required) — Script tag of the Worker.
  - example: `"0123456789abcdef0123456789abcdef"`
- `build_uuid` (`retryWorkerBuild.path.build_uuid`; string, required) — UUID of the build, as returned by builds list.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf builds retry <build-uuid> \
    --worker <worker>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/workers/$SCRIPT_TAG/builds/$BUILD_UUID/retry \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Build created successfully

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

- `errors` (`retryWorkerBuild.response.200.errors`; array of object, required)
  - `message` (`retryWorkerBuild.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`retryWorkerBuild.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`retryWorkerBuild.response.200.messages`; array of string, required)
- `result` (`retryWorkerBuild.response.200.result`; object, required)
  - `build_outcome` (`retryWorkerBuild.response.200.result.build_outcome`; string, optional, nullable)
    - one of `"success"`, `"fail"`, `"skipped"`, `"cancelled"`, `"terminated"` · example: `"success"`
  - `build_trigger_metadata` (`retryWorkerBuild.response.200.result.build_trigger_metadata`; object, optional)
    - `author` (`retryWorkerBuild.response.200.result.build_trigger_metadata.author`; string, optional)
      - example: `"developer@cloudflare.com"`
    - `branch` (`retryWorkerBuild.response.200.result.build_trigger_metadata.branch`; string, optional) — Git branch name.
      - example: `"main"`
    - `build_command` (`retryWorkerBuild.response.200.result.build_trigger_metadata.build_command`; string, optional) — Command to build the Worker.
      - example: `"npm run build"`
    - `build_token_name` (`retryWorkerBuild.response.200.result.build_trigger_metadata.build_token_name`; string, optional)
      - example: `"My Build Token"`
    - `build_token_uuid` (`retryWorkerBuild.response.200.result.build_trigger_metadata.build_token_uuid`; string, optional) — UUID of the build token used when deploying the Worker.
      - format: `uuid`
    - `build_trigger_source` (`retryWorkerBuild.response.200.result.build_trigger_metadata.build_trigger_source`; string, optional)
      - one of `"push"`, `"pull_request"`, `"manual"`, `"api"` · example: `"push"`
    - `commit_hash` (`retryWorkerBuild.response.200.result.build_trigger_metadata.commit_hash`; string, optional) — Git commit hash
      - example: `"abc123def456"`
    - `commit_message` (`retryWorkerBuild.response.200.result.build_trigger_metadata.commit_message`; string, optional)
      - example: `"Add new feature"`
    - `deploy_command` (`retryWorkerBuild.response.200.result.build_trigger_metadata.deploy_command`; string, optional) — Command to deploy the Worker.
      - example: `"npx wrangler deploy"`
    - `environment_variables` (`retryWorkerBuild.response.200.result.build_trigger_metadata.environment_variables`; map of string, optional)
    - `provider_account_name` (`retryWorkerBuild.response.200.result.build_trigger_metadata.provider_account_name`; string, optional) — Human-readable name of the account or namespace that owns the repository.
      - example: `"Cloudflare"`
    - `provider_type` (`retryWorkerBuild.response.200.result.build_trigger_metadata.provider_type`; string, optional) — Source control provider.
      - one of `"github"`, `"gitlab"`, `"gitlab_internal"`, `"origin"` · example: `"github"`
    - `repo_name` (`retryWorkerBuild.response.200.result.build_trigger_metadata.repo_name`; string, optional) — Human-readable repository name.
      - example: `"workers-sdk"`
    - `root_directory` (`retryWorkerBuild.response.200.result.build_trigger_metadata.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
      - example: `"/"`
  - `build_uuid` (`retryWorkerBuild.response.200.result.build_uuid`; string, optional) — Build UUID.
    - format: `uuid`
  - `created_on` (`retryWorkerBuild.response.200.result.created_on`; string, optional)
    - format: `date-time`
  - `deploy_hook` (`retryWorkerBuild.response.200.result.deploy_hook`; object, optional, nullable)
    - `deploy_hook_name` (`retryWorkerBuild.response.200.result.deploy_hook.deploy_hook_name`; string, optional) — Deploy hook name (1-58 characters).
      - maxLength: `58` · minLength: `1` · example: `"Production Deploy Hook"`
  - `initializing_on` (`retryWorkerBuild.response.200.result.initializing_on`; string, optional, nullable)
    - format: `date-time`
  - `modified_on` (`retryWorkerBuild.response.200.result.modified_on`; string, optional)
    - format: `date-time`
  - `preview_url` (`retryWorkerBuild.response.200.result.preview_url`; string, optional) — URL serving the Worker version this build deployed. Only returned by Get build by UUID, and only once the build has produced a preview artifact.
    - format: `uri` · example: `"https://abc123-my-worker.my-subdomain.workers.dev"`
  - `pull_request` (`retryWorkerBuild.response.200.result.pull_request`; object, optional, nullable)
    - `closed_on` (`retryWorkerBuild.response.200.result.pull_request.closed_on`; string, optional, nullable)
      - format: `date-time`
    - `created_on` (`retryWorkerBuild.response.200.result.pull_request.created_on`; string, optional)
      - format: `date-time`
    - `pull_request_url` (`retryWorkerBuild.response.200.result.pull_request.pull_request_url`; string, optional)
      - format: `uri` · example: `"https://github.com/cloudflare/workers-sdk/pull/123"`
  - `running_on` (`retryWorkerBuild.response.200.result.running_on`; string, optional, nullable)
    - format: `date-time`
  - `status` (`retryWorkerBuild.response.200.result.status`; string, optional)
    - one of `"queued"`, `"initializing"`, `"running"`, `"stopped"` · example: `"running"`
  - `stopped_on` (`retryWorkerBuild.response.200.result.stopped_on`; string, optional, nullable)
    - format: `date-time`
  - `trigger` (`retryWorkerBuild.response.200.result.trigger`; object, optional) — Trigger information without build_token_uuid
    - `branch_excludes` (`retryWorkerBuild.response.200.result.trigger.branch_excludes`; array of string, optional) — Branch patterns that must not start builds.
      - example: `[]`
    - `branch_includes` (`retryWorkerBuild.response.200.result.trigger.branch_includes`; array of string, optional) — Branch patterns that can start builds.
      - example: `["main"]`
    - `build_caching_enabled` (`retryWorkerBuild.response.200.result.trigger.build_caching_enabled`; boolean, optional) — Whether builds reuse cached dependencies and build artifacts.
      - default: `false` · example: `false`
    - `build_command` (`retryWorkerBuild.response.200.result.trigger.build_command`; string, optional) — Command to build the Worker.
      - example: `"npm run build"`
    - `created_on` (`retryWorkerBuild.response.200.result.trigger.created_on`; string, optional)
      - format: `date-time`
    - `deleted_on` (`retryWorkerBuild.response.200.result.trigger.deleted_on`; string, optional, nullable)
      - format: `date-time`
    - `deploy_command` (`retryWorkerBuild.response.200.result.trigger.deploy_command`; string, optional) — Command to deploy the Worker.
      - example: `"npx wrangler deploy"`
    - `external_script_id` (`retryWorkerBuild.response.200.result.trigger.external_script_id`; string, optional) — System-generated tag of the Worker. This is not the Worker name.
      - example: `"0123456789abcdef0123456789abcdef"`
    - `modified_on` (`retryWorkerBuild.response.200.result.trigger.modified_on`; string, optional)
      - format: `date-time`
    - `path_excludes` (`retryWorkerBuild.response.200.result.trigger.path_excludes`; array of string, optional) — Path patterns that must not start builds.
      - example: `["*.md"]`
    - `path_includes` (`retryWorkerBuild.response.200.result.trigger.path_includes`; array of string, optional) — Path patterns that can start builds.
      - default: `["*"]` · example: `["*"]`
    - `repo_connection` (`retryWorkerBuild.response.200.result.trigger.repo_connection`; object, optional)
      - `created_on` (`retryWorkerBuild.response.200.result.trigger.repo_connection.created_on`; string, optional)
        - format: `date-time`
      - `deleted_on` (`retryWorkerBuild.response.200.result.trigger.repo_connection.deleted_on`; string, optional, nullable)
        - format: `date-time`
      - `modified_on` (`retryWorkerBuild.response.200.result.trigger.repo_connection.modified_on`; string, optional)
        - format: `date-time`
      - `provider_account_id` (`retryWorkerBuild.response.200.result.trigger.repo_connection.provider_account_id`; string, optional) — Provider-specific identifier of the account or namespace that owns the repository.
        - example: `"cloudflare"`
      - `provider_account_name` (`retryWorkerBuild.response.200.result.trigger.repo_connection.provider_account_name`; string, optional) — Human-readable name of the account or namespace that owns the repository.
        - example: `"Cloudflare"`
      - `provider_type` (`retryWorkerBuild.response.200.result.trigger.repo_connection.provider_type`; string, optional) — Source control provider.
        - one of `"github"`, `"gitlab"`, `"gitlab_internal"`, `"origin"` · example: `"github"`
      - `repo_connection_uuid` (`retryWorkerBuild.response.200.result.trigger.repo_connection.repo_connection_uuid`; string, optional) — Repository connection UUID.
        - format: `uuid`
      - `repo_id` (`retryWorkerBuild.response.200.result.trigger.repo_connection.repo_id`; string, optional) — Provider-specific repository identifier.
        - example: `"workers-sdk"`
      - `repo_name` (`retryWorkerBuild.response.200.result.trigger.repo_connection.repo_name`; string, optional) — Human-readable repository name.
        - example: `"workers-sdk"`
    - `root_directory` (`retryWorkerBuild.response.200.result.trigger.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
      - example: `"/"`
    - `trigger_name` (`retryWorkerBuild.response.200.result.trigger.trigger_name`; string, optional) — Human-readable name of the build trigger.
      - example: `"Production Deploy"`
    - `trigger_uuid` (`retryWorkerBuild.response.200.result.trigger.trigger_uuid`; string, optional) — Trigger UUID.
      - format: `uuid`
- `success` (`retryWorkerBuild.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`retryWorkerBuild.response.200.result_info`; object, optional)
  - `count` (`retryWorkerBuild.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`retryWorkerBuild.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`retryWorkerBuild.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`retryWorkerBuild.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`retryWorkerBuild.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`retryWorkerBuild.response.400.errors`; array of object, required)
  - `message` (`retryWorkerBuild.response.400.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`retryWorkerBuild.response.400.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`retryWorkerBuild.response.400.messages`; array of string, required)
  - example: `[]`
- `result` (`retryWorkerBuild.response.400.result`; object, required, nullable)
- `success` (`retryWorkerBuild.response.400.success`; boolean, required)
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

- `errors` (`retryWorkerBuild.response.401.errors`; array of object, required)
  - `message` (`retryWorkerBuild.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`retryWorkerBuild.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`retryWorkerBuild.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`retryWorkerBuild.response.401.result`; object, required, nullable)
- `success` (`retryWorkerBuild.response.401.success`; boolean, required)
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

- `errors` (`retryWorkerBuild.response.404.errors`; array of object, required)
  - `message` (`retryWorkerBuild.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`retryWorkerBuild.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`retryWorkerBuild.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`retryWorkerBuild.response.404.result`; object, required, nullable)
- `success` (`retryWorkerBuild.response.404.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/methods/retry/index.md
