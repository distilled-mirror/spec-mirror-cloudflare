---
title: "Get builds by Worker version"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get builds by Worker version

Path: API Reference › Builds › Versions

`GET /accounts/{account_id}/builds/builds`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/builds`

Retrieve builds associated with one or more Worker version IDs.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers CI Write`, `Workers CI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getBuildsByVersionIds.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`

## Query parameters

- `version_ids` (`getBuildsByVersionIds.query.version_ids`; string, required) — Comma-separated list of version UUIDs (max 20).
  - example: `"123e4567-e89b-12d3-a456-426614174000,223e4567-e89b-12d3-a456-426614174001"`

## Code samples

### cf CLI

```cf
cf builds versions get \
    --version-ids <version-ids>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/builds \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "version_ids=$VERSION_IDS"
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
  "result": {
    "builds": {
      "property1": {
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
      "property2": {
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

- `errors` (`getBuildsByVersionIds.response.200.errors`; array of object, required)
  - `message` (`getBuildsByVersionIds.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`getBuildsByVersionIds.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`getBuildsByVersionIds.response.200.messages`; array of string, required)
- `result` (`getBuildsByVersionIds.response.200.result`; object, required)
  - `builds` (`getBuildsByVersionIds.response.200.result.builds`; map of builds\_BuildResponse, optional)
- `success` (`getBuildsByVersionIds.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`getBuildsByVersionIds.response.200.result_info`; object, optional)
  - `count` (`getBuildsByVersionIds.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`getBuildsByVersionIds.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`getBuildsByVersionIds.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`getBuildsByVersionIds.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`getBuildsByVersionIds.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`getBuildsByVersionIds.response.401.errors`; array of object, required)
  - `message` (`getBuildsByVersionIds.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`getBuildsByVersionIds.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`getBuildsByVersionIds.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`getBuildsByVersionIds.response.401.result`; object, required, nullable)
- `success` (`getBuildsByVersionIds.response.401.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/versions/methods/get/index.md
