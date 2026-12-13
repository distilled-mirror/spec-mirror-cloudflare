---
title: "Get preview"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get preview

Path: API Reference › Builds › Previews

`GET /accounts/{account_id}/builds/workers/{script_tag}/previews/{preview_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/workers/{script_tag}/previews/{preview_id}`

Retrieve a single Preview of a Worker, including the build settings it currently uses.

Accepted token permissions (at least one required): `Workers CI Write`, `Workers CI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getWorkerPreview.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `script_tag` (`getWorkerPreview.path.script_tag`; string, required) — Script tag of the Worker.
  - example: `"0123456789abcdef0123456789abcdef"`
- `preview_id` (`getWorkerPreview.path.preview_id`; string, required) — ID of the Preview.
  - example: `"0123456789abcdef0123456789abcdef"`

## Code samples

### cf CLI

```cf
cf builds previews get <preview> \
    --worker <worker>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/workers/$SCRIPT_TAG/previews/$PREVIEW_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Preview retrieved successfully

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

- `errors` (`getWorkerPreview.response.200.errors`; array of object, required)
  - `message` (`getWorkerPreview.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`getWorkerPreview.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`getWorkerPreview.response.200.messages`; array of string, required)
- `result` (`getWorkerPreview.response.200.result`; object, required) — A single Preview of a Worker, with the build settings it currently uses.
  - `auto_build` (`getWorkerPreview.response.200.result.auto_build`; boolean, optional) — Whether pushes to the git branch build this Preview. Deploy hooks, manual builds, and retries run regardless of this setting.
    - example: `true`
  - `auto_delete` (`getWorkerPreview.response.200.result.auto_delete`; boolean, optional) — Whether deleting the git branch also deletes this Preview.
    - example: `true`
  - `branch` (`getWorkerPreview.response.200.result.branch`; string, optional) — Git branch name.
    - example: `"main"`
  - `preview_id` (`getWorkerPreview.response.200.result.preview_id`; string, optional) — System-generated tag of the Worker. This is not the Worker name.
    - example: `"0123456789abcdef0123456789abcdef"`
  - `settings` (`getWorkerPreview.response.200.result.settings`; object, optional) — Build and deploy settings for a Worker script environment
    - `build_caching_enabled` (`getWorkerPreview.response.200.result.settings.build_caching_enabled`; boolean, optional) — Whether builds reuse cached dependencies and build artifacts.
      - default: `false` · example: `false`
    - `build_command` (`getWorkerPreview.response.200.result.settings.build_command`; string, optional) — Command to build the Worker.
      - example: `"npm run build"`
    - `build_token_uuid` (`getWorkerPreview.response.200.result.settings.build_token_uuid`; string, optional) — UUID of the build token used when deploying the Worker.
      - format: `uuid`
    - `deploy_command` (`getWorkerPreview.response.200.result.settings.deploy_command`; string, optional) — Command to deploy the Worker.
      - example: `"npx wrangler deploy"`
    - `environment_variables` (`getWorkerPreview.response.200.result.settings.environment_variables`; map of object, optional)
      - example: `{"API_KEY":{"created_on":"2023-01-01T00:00:00Z","is_secret":true,"value":null},"NODE_ENV":{"created_on":"2023-01-01T00:00:00Z","is_secret":false,"value":"production"}}`
    - `path_excludes` (`getWorkerPreview.response.200.result.settings.path_excludes`; array of string, optional) — Path patterns that must not start builds.
      - example: `["*.md"]`
    - `path_includes` (`getWorkerPreview.response.200.result.settings.path_includes`; array of string, optional) — Path patterns that can start builds.
      - default: `["*"]` · example: `["*"]`
    - `proposed_deploy_command` (`getWorkerPreview.response.200.result.settings.proposed_deploy_command`; string, optional, nullable) — Deploy command proposed for migrating this Worker to Previews. Only returned on previews_base_config, and only while the Worker still has a legacy non-production trigger to migrate. Null when the existing deploy command cannot be rewritten automatically, in which case migrate_to_previews needs an explicit deploy_command.
      - example: `"npx wrangler preview"`
    - `root_directory` (`getWorkerPreview.response.200.result.settings.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
      - example: `"/"`
- `success` (`getWorkerPreview.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`getWorkerPreview.response.200.result_info`; object, optional)
  - `count` (`getWorkerPreview.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`getWorkerPreview.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`getWorkerPreview.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`getWorkerPreview.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`getWorkerPreview.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`getWorkerPreview.response.401.errors`; array of object, required)
  - `message` (`getWorkerPreview.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`getWorkerPreview.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`getWorkerPreview.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`getWorkerPreview.response.401.result`; object, required, nullable)
- `success` (`getWorkerPreview.response.401.success`; boolean, required)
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

- `errors` (`getWorkerPreview.response.404.errors`; array of object, required)
  - `message` (`getWorkerPreview.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`getWorkerPreview.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`getWorkerPreview.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`getWorkerPreview.response.404.result`; object, required, nullable)
- `success` (`getWorkerPreview.response.404.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/previews/methods/get/index.md
