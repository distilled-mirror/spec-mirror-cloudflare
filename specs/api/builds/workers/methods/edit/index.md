---
title: "Update Worker build configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Worker build configuration

Path: API Reference › Builds › Workers

`PATCH /accounts/{account_id}/builds/workers/{script_tag}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/workers/{script_tag}`

Update the build configuration for a Worker script. Supports partial updates to git repository settings, production build settings, and Preview settings.

Accepted token permissions (at least one required): `Workers CI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`updateWorkerBuild.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `script_tag` (`updateWorkerBuild.path.script_tag`; string, required) — Script tag of the Worker.
  - example: `"0123456789abcdef0123456789abcdef"`

## Query parameters

- `patch_existing_previews` (`updateWorkerBuild.query.patch_existing_previews`; string, optional) — Apply a previews_base_config patch to every existing Preview of the Worker as well as to the base config.
  - one of `"true"`, `"false"` · default: `"false"`

## Request body

_Required._

- `git_repository` (`updateWorkerBuild.git_repository`; object, optional) — Git repository settings to update
  - `branch` (`updateWorkerBuild.git_repository.branch`; string, optional) — New git branch to watch for builds
    - maxLength: `256` · minLength: `1` · example: `"main"`
- `previews_base_config` (`updateWorkerBuild.previews_base_config`; object, optional) — Partial build settings for updating a Worker build configuration
  - `build_caching_enabled` (`updateWorkerBuild.previews_base_config.build_caching_enabled`; boolean, optional) — Whether builds reuse cached dependencies and build artifacts.
    - default: `false` · example: `false`
  - `build_command` (`updateWorkerBuild.previews_base_config.build_command`; string, optional) — Command to build the Worker.
    - example: `"npm run build"`
  - `build_token_uuid` (`updateWorkerBuild.previews_base_config.build_token_uuid`; string, optional) — UUID of the build token used when deploying the Worker.
    - format: `uuid`
  - `deploy_command` (`updateWorkerBuild.previews_base_config.deploy_command`; string, optional) — Command to deploy the Worker.
    - example: `"npx wrangler deploy"`
  - `environment_variables` (`updateWorkerBuild.previews_base_config.environment_variables`; map of object, optional) — Environment variable updates. Set the variable entry to null to delete it.
  - `path_excludes` (`updateWorkerBuild.previews_base_config.path_excludes`; array of string, optional) — Path patterns that must not start builds.
    - example: `["*.md"]`
  - `path_includes` (`updateWorkerBuild.previews_base_config.path_includes`; array of string, optional) — Path patterns that can start builds.
    - default: `["*"]` · example: `["*"]`
  - `root_directory` (`updateWorkerBuild.previews_base_config.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
    - example: `"/"`
- `previews_enabled` (`updateWorkerBuild.previews_enabled`; boolean, optional) — Enable or disable Previews for this Worker. Enabling requires previews_base_config to already exist or to be sent in the same request.
  - example: `true`
- `production_settings` (`updateWorkerBuild.production_settings`; object, optional) — Partial build settings for updating a Worker build configuration
  - `build_caching_enabled` (`updateWorkerBuild.production_settings.build_caching_enabled`; boolean, optional) — Whether builds reuse cached dependencies and build artifacts.
    - default: `false` · example: `false`
  - `build_command` (`updateWorkerBuild.production_settings.build_command`; string, optional) — Command to build the Worker.
    - example: `"npm run build"`
  - `build_token_uuid` (`updateWorkerBuild.production_settings.build_token_uuid`; string, optional) — UUID of the build token used when deploying the Worker.
    - format: `uuid`
  - `deploy_command` (`updateWorkerBuild.production_settings.deploy_command`; string, optional) — Command to deploy the Worker.
    - example: `"npx wrangler deploy"`
  - `environment_variables` (`updateWorkerBuild.production_settings.environment_variables`; map of object, optional) — Environment variable updates. Set the variable entry to null to delete it.
  - `path_excludes` (`updateWorkerBuild.production_settings.path_excludes`; array of string, optional) — Path patterns that must not start builds.
    - example: `["*.md"]`
  - `path_includes` (`updateWorkerBuild.production_settings.path_includes`; array of string, optional) — Path patterns that can start builds.
    - default: `["*"]` · example: `["*"]`
  - `root_directory` (`updateWorkerBuild.production_settings.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
    - example: `"/"`

## Example request

```json
{
  "production_settings": {
    "build_command": "npm run build:production",
    "deploy_command": "npx wrangler deploy --env production"
  }
}
```

## Code samples

### cf CLI

```cf
cf builds workers edit <worker>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/workers/$SCRIPT_TAG \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"production_settings":{"build_command":"npm run build:production","deploy_command":"npx wrangler deploy --env production"}}'
```

## Responses

### 200

Worker build configuration updated successfully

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
    "git_repository": {
      "branch": "main",
      "grant_id": "string",
      "provider_account_id": "cloudflare",
      "provider_account_name": "Cloudflare",
      "provider_type": "github",
      "repo_id": "workers-sdk",
      "repo_name": "workers-sdk"
    },
    "previews_base_config": {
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
    },
    "previews_enabled": false,
    "production_settings": {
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
    },
    "script_tag": "0123456789abcdef0123456789abcdef"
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

- `errors` (`updateWorkerBuild.response.200.errors`; array of object, required)
  - `message` (`updateWorkerBuild.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`updateWorkerBuild.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`updateWorkerBuild.response.200.messages`; array of string, required)
- `result` (`updateWorkerBuild.response.200.result`; object, required) — Worker build configuration including git repository linkage, production settings, and Preview settings
  - `git_repository` (`updateWorkerBuild.response.200.result.git_repository`; object, optional) — Git repository details linked to a Worker script build configuration
    - `branch` (`updateWorkerBuild.response.200.result.git_repository.branch`; string, optional) — Git branch to watch for builds
      - maxLength: `256` · minLength: `1` · example: `"main"`
    - `grant_id` (`updateWorkerBuild.response.200.result.git_repository.grant_id`; string, optional, nullable) — Internal grant ID for GitLab internal integrations
    - `provider_account_id` (`updateWorkerBuild.response.200.result.git_repository.provider_account_id`; string, optional) — Provider-specific identifier of the account or namespace that owns the repository.
      - example: `"cloudflare"`
    - `provider_account_name` (`updateWorkerBuild.response.200.result.git_repository.provider_account_name`; string, optional) — Human-readable name of the account or namespace that owns the repository.
      - example: `"Cloudflare"`
    - `provider_type` (`updateWorkerBuild.response.200.result.git_repository.provider_type`; string, optional) — Source control provider.
      - one of `"github"`, `"gitlab"`, `"gitlab_internal"`, `"origin"` · example: `"github"`
    - `repo_id` (`updateWorkerBuild.response.200.result.git_repository.repo_id`; string, optional) — Provider-specific repository identifier.
      - example: `"workers-sdk"`
    - `repo_name` (`updateWorkerBuild.response.200.result.git_repository.repo_name`; string, optional) — Human-readable repository name.
      - example: `"workers-sdk"`
  - `previews_base_config` (`updateWorkerBuild.response.200.result.previews_base_config`; object, optional) — Build and deploy settings for a Worker script environment
    - `build_caching_enabled` (`updateWorkerBuild.response.200.result.previews_base_config.build_caching_enabled`; boolean, optional) — Whether builds reuse cached dependencies and build artifacts.
      - default: `false` · example: `false`
    - `build_command` (`updateWorkerBuild.response.200.result.previews_base_config.build_command`; string, optional) — Command to build the Worker.
      - example: `"npm run build"`
    - `build_token_uuid` (`updateWorkerBuild.response.200.result.previews_base_config.build_token_uuid`; string, optional) — UUID of the build token used when deploying the Worker.
      - format: `uuid`
    - `deploy_command` (`updateWorkerBuild.response.200.result.previews_base_config.deploy_command`; string, optional) — Command to deploy the Worker.
      - example: `"npx wrangler deploy"`
    - `environment_variables` (`updateWorkerBuild.response.200.result.previews_base_config.environment_variables`; map of object, optional)
      - example: `{"API_KEY":{"created_on":"2023-01-01T00:00:00Z","is_secret":true,"value":null},"NODE_ENV":{"created_on":"2023-01-01T00:00:00Z","is_secret":false,"value":"production"}}`
    - `path_excludes` (`updateWorkerBuild.response.200.result.previews_base_config.path_excludes`; array of string, optional) — Path patterns that must not start builds.
      - example: `["*.md"]`
    - `path_includes` (`updateWorkerBuild.response.200.result.previews_base_config.path_includes`; array of string, optional) — Path patterns that can start builds.
      - default: `["*"]` · example: `["*"]`
    - `proposed_deploy_command` (`updateWorkerBuild.response.200.result.previews_base_config.proposed_deploy_command`; string, optional, nullable) — Deploy command proposed for migrating this Worker to Previews. Only returned on previews_base_config, and only while the Worker still has a legacy non-production trigger to migrate. Null when the existing deploy command cannot be rewritten automatically, in which case migrate_to_previews needs an explicit deploy_command.
      - example: `"npx wrangler preview"`
    - `root_directory` (`updateWorkerBuild.response.200.result.previews_base_config.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
      - example: `"/"`
  - `previews_enabled` (`updateWorkerBuild.response.200.result.previews_enabled`; boolean, optional) — Whether Previews are enabled for this Worker
    - example: `false`
  - `production_settings` (`updateWorkerBuild.response.200.result.production_settings`; object, optional) — Build and deploy settings for a Worker script environment
    - `build_caching_enabled` (`updateWorkerBuild.response.200.result.production_settings.build_caching_enabled`; boolean, optional) — Whether builds reuse cached dependencies and build artifacts.
      - default: `false` · example: `false`
    - `build_command` (`updateWorkerBuild.response.200.result.production_settings.build_command`; string, optional) — Command to build the Worker.
      - example: `"npm run build"`
    - `build_token_uuid` (`updateWorkerBuild.response.200.result.production_settings.build_token_uuid`; string, optional) — UUID of the build token used when deploying the Worker.
      - format: `uuid`
    - `deploy_command` (`updateWorkerBuild.response.200.result.production_settings.deploy_command`; string, optional) — Command to deploy the Worker.
      - example: `"npx wrangler deploy"`
    - `environment_variables` (`updateWorkerBuild.response.200.result.production_settings.environment_variables`; map of object, optional)
      - example: `{"API_KEY":{"created_on":"2023-01-01T00:00:00Z","is_secret":true,"value":null},"NODE_ENV":{"created_on":"2023-01-01T00:00:00Z","is_secret":false,"value":"production"}}`
    - `path_excludes` (`updateWorkerBuild.response.200.result.production_settings.path_excludes`; array of string, optional) — Path patterns that must not start builds.
      - example: `["*.md"]`
    - `path_includes` (`updateWorkerBuild.response.200.result.production_settings.path_includes`; array of string, optional) — Path patterns that can start builds.
      - default: `["*"]` · example: `["*"]`
    - `proposed_deploy_command` (`updateWorkerBuild.response.200.result.production_settings.proposed_deploy_command`; string, optional, nullable) — Deploy command proposed for migrating this Worker to Previews. Only returned on previews_base_config, and only while the Worker still has a legacy non-production trigger to migrate. Null when the existing deploy command cannot be rewritten automatically, in which case migrate_to_previews needs an explicit deploy_command.
      - example: `"npx wrangler preview"`
    - `root_directory` (`updateWorkerBuild.response.200.result.production_settings.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
      - example: `"/"`
  - `script_tag` (`updateWorkerBuild.response.200.result.script_tag`; string, optional) — System-generated tag of the Worker. This is not the Worker name.
    - example: `"0123456789abcdef0123456789abcdef"`
- `success` (`updateWorkerBuild.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`updateWorkerBuild.response.200.result_info`; object, optional)
  - `count` (`updateWorkerBuild.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`updateWorkerBuild.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`updateWorkerBuild.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`updateWorkerBuild.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`updateWorkerBuild.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`updateWorkerBuild.response.400.errors`; array of object, required)
  - `message` (`updateWorkerBuild.response.400.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`updateWorkerBuild.response.400.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`updateWorkerBuild.response.400.messages`; array of string, required)
  - example: `[]`
- `result` (`updateWorkerBuild.response.400.result`; object, required, nullable)
- `success` (`updateWorkerBuild.response.400.success`; boolean, required)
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

- `errors` (`updateWorkerBuild.response.401.errors`; array of object, required)
  - `message` (`updateWorkerBuild.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`updateWorkerBuild.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`updateWorkerBuild.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`updateWorkerBuild.response.401.result`; object, required, nullable)
- `success` (`updateWorkerBuild.response.401.success`; boolean, required)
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

- `errors` (`updateWorkerBuild.response.404.errors`; array of object, required)
  - `message` (`updateWorkerBuild.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`updateWorkerBuild.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`updateWorkerBuild.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`updateWorkerBuild.response.404.result`; object, required, nullable)
- `success` (`updateWorkerBuild.response.404.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/workers/methods/edit/index.md
