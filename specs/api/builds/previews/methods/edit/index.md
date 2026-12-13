---
title: "Update preview"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update preview

Path: API Reference › Builds › Previews

`PATCH /accounts/{account_id}/builds/workers/{script_tag}/previews/{preview_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/workers/{script_tag}/previews/{preview_id}`

Update a single Preview of a Worker. Supports partial updates to the tracked branch, the automation flags, and the build settings.

Accepted token permissions (at least one required): `Workers CI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`updateWorkerPreview.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `script_tag` (`updateWorkerPreview.path.script_tag`; string, required) — Script tag of the Worker.
  - example: `"0123456789abcdef0123456789abcdef"`
- `preview_id` (`updateWorkerPreview.path.preview_id`; string, required) — ID of the Preview.
  - example: `"0123456789abcdef0123456789abcdef"`

## Request body

_Required._

- `auto_build` (`updateWorkerPreview.auto_build`; boolean, optional) — Whether pushes to the git branch build this Preview. Deploy hooks, manual builds, and retries run regardless of this setting.
  - example: `true`
- `auto_delete` (`updateWorkerPreview.auto_delete`; boolean, optional) — Whether deleting the git branch also deletes this Preview.
  - example: `true`
- `branch` (`updateWorkerPreview.branch`; string, optional) — Git branch this Preview tracks
  - maxLength: `256` · minLength: `1` · example: `"feature-branch"`
- `settings` (`updateWorkerPreview.settings`; object, optional) — Partial build settings for updating a Worker build configuration
  - `build_caching_enabled` (`updateWorkerPreview.settings.build_caching_enabled`; boolean, optional) — Whether builds reuse cached dependencies and build artifacts.
    - default: `false` · example: `false`
  - `build_command` (`updateWorkerPreview.settings.build_command`; string, optional) — Command to build the Worker.
    - example: `"npm run build"`
  - `build_token_uuid` (`updateWorkerPreview.settings.build_token_uuid`; string, optional) — UUID of the build token used when deploying the Worker.
    - format: `uuid`
  - `deploy_command` (`updateWorkerPreview.settings.deploy_command`; string, optional) — Command to deploy the Worker.
    - example: `"npx wrangler deploy"`
  - `environment_variables` (`updateWorkerPreview.settings.environment_variables`; map of object, optional) — Environment variable updates. Set the variable entry to null to delete it.
  - `path_excludes` (`updateWorkerPreview.settings.path_excludes`; array of string, optional) — Path patterns that must not start builds.
    - example: `["*.md"]`
  - `path_includes` (`updateWorkerPreview.settings.path_includes`; array of string, optional) — Path patterns that can start builds.
    - default: `["*"]` · example: `["*"]`
  - `root_directory` (`updateWorkerPreview.settings.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
    - example: `"/"`

## Example request

```json
{
  "auto_build": false,
  "settings": {
    "build_command": "npm run build:preview"
  }
}
```

## Code samples

### cf CLI

```cf
cf builds previews edit <preview> \
    --worker <worker>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/workers/$SCRIPT_TAG/previews/$PREVIEW_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"auto_build":false,"settings":{"build_command":"npm run build:preview"}}'
```

## Responses

### 200

Preview updated successfully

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
    "auto_build": true,
    "auto_delete": true,
    "branch": "main",
    "preview_id": "0123456789abcdef0123456789abcdef",
    "settings": {
      "build_caching_enabled": false,
      "build_command": "npm run build",
      "build_token_uuid": "1c10a4ff-51e0-4299-b6fb-452049829753",
      "deploy_command": "npx wrangler deploy",
      "environment_variables": {
        "API_KEY": {
          "created_on": "2023-01-01T00:00:00Z",
          "is_secret": true,
          "value": null
        },
        "NODE_ENV": {
          "created_on": "2023-01-01T00:00:00Z",
          "is_secret": false,
          "value": "production"
        }
      },
      "path_excludes": [
        "*.md"
      ],
      "path_includes": [
        "*"
      ],
      "proposed_deploy_command": "npx wrangler preview",
      "root_directory": "/"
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

- `errors` (`updateWorkerPreview.response.200.errors`; array of object, required)
  - `message` (`updateWorkerPreview.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`updateWorkerPreview.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`updateWorkerPreview.response.200.messages`; array of string, required)
- `result` (`updateWorkerPreview.response.200.result`; object, required) — A single Preview of a Worker, with the build settings it currently uses.
  - `auto_build` (`updateWorkerPreview.response.200.result.auto_build`; boolean, optional) — Whether pushes to the git branch build this Preview. Deploy hooks, manual builds, and retries run regardless of this setting.
    - example: `true`
  - `auto_delete` (`updateWorkerPreview.response.200.result.auto_delete`; boolean, optional) — Whether deleting the git branch also deletes this Preview.
    - example: `true`
  - `branch` (`updateWorkerPreview.response.200.result.branch`; string, optional) — Git branch name.
    - example: `"main"`
  - `preview_id` (`updateWorkerPreview.response.200.result.preview_id`; string, optional) — System-generated tag of the Worker. This is not the Worker name.
    - example: `"0123456789abcdef0123456789abcdef"`
  - `settings` (`updateWorkerPreview.response.200.result.settings`; object, optional) — Build and deploy settings for a Worker script environment
    - `build_caching_enabled` (`updateWorkerPreview.response.200.result.settings.build_caching_enabled`; boolean, optional) — Whether builds reuse cached dependencies and build artifacts.
      - default: `false` · example: `false`
    - `build_command` (`updateWorkerPreview.response.200.result.settings.build_command`; string, optional) — Command to build the Worker.
      - example: `"npm run build"`
    - `build_token_uuid` (`updateWorkerPreview.response.200.result.settings.build_token_uuid`; string, optional) — UUID of the build token used when deploying the Worker.
      - format: `uuid`
    - `deploy_command` (`updateWorkerPreview.response.200.result.settings.deploy_command`; string, optional) — Command to deploy the Worker.
      - example: `"npx wrangler deploy"`
    - `environment_variables` (`updateWorkerPreview.response.200.result.settings.environment_variables`; map of object, optional)
      - example: `{"API_KEY":{"created_on":"2023-01-01T00:00:00Z","is_secret":true,"value":null},"NODE_ENV":{"created_on":"2023-01-01T00:00:00Z","is_secret":false,"value":"production"}}`
    - `path_excludes` (`updateWorkerPreview.response.200.result.settings.path_excludes`; array of string, optional) — Path patterns that must not start builds.
      - example: `["*.md"]`
    - `path_includes` (`updateWorkerPreview.response.200.result.settings.path_includes`; array of string, optional) — Path patterns that can start builds.
      - default: `["*"]` · example: `["*"]`
    - `proposed_deploy_command` (`updateWorkerPreview.response.200.result.settings.proposed_deploy_command`; string, optional, nullable) — Deploy command proposed for migrating this Worker to Previews. Only returned on previews_base_config, and only while the Worker still has a legacy non-production trigger to migrate. Null when the existing deploy command cannot be rewritten automatically, in which case migrate_to_previews needs an explicit deploy_command.
      - example: `"npx wrangler preview"`
    - `root_directory` (`updateWorkerPreview.response.200.result.settings.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
      - example: `"/"`
- `success` (`updateWorkerPreview.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`updateWorkerPreview.response.200.result_info`; object, optional)
  - `count` (`updateWorkerPreview.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`updateWorkerPreview.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`updateWorkerPreview.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`updateWorkerPreview.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`updateWorkerPreview.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`updateWorkerPreview.response.400.errors`; array of object, required)
  - `message` (`updateWorkerPreview.response.400.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`updateWorkerPreview.response.400.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`updateWorkerPreview.response.400.messages`; array of string, required)
  - example: `[]`
- `result` (`updateWorkerPreview.response.400.result`; object, required, nullable)
- `success` (`updateWorkerPreview.response.400.success`; boolean, required)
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

- `errors` (`updateWorkerPreview.response.401.errors`; array of object, required)
  - `message` (`updateWorkerPreview.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`updateWorkerPreview.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`updateWorkerPreview.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`updateWorkerPreview.response.401.result`; object, required, nullable)
- `success` (`updateWorkerPreview.response.401.success`; boolean, required)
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

- `errors` (`updateWorkerPreview.response.404.errors`; array of object, required)
  - `message` (`updateWorkerPreview.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`updateWorkerPreview.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`updateWorkerPreview.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`updateWorkerPreview.response.404.result`; object, required, nullable)
- `success` (`updateWorkerPreview.response.404.success`; boolean, required)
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

- `errors` (`updateWorkerPreview.response.409.errors`; array of object, required)
  - `message` (`updateWorkerPreview.response.409.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`updateWorkerPreview.response.409.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`updateWorkerPreview.response.409.messages`; array of string, required)
  - example: `[]`
- `result` (`updateWorkerPreview.response.409.result`; object, required, nullable)
- `success` (`updateWorkerPreview.response.409.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/previews/methods/edit/index.md
