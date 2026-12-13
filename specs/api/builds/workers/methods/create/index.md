---
title: "Create Worker build configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Worker build configuration

Path: API Reference › Builds › Workers

`POST /accounts/{account_id}/builds/workers`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/workers`

Connect a Worker tag to a repository and production build settings.

Accepted token permissions (at least one required): `Workers CI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`createWorkerBuild.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`

## Request body

_Required._

- `git_repository` (`createWorkerBuild.git_repository`; builds\_CreateWorkerGitRepositoryInput, required)
  - every option has:
    - `branch` (`<option>.branch`; string, required) — Git branch to watch for builds
      - maxLength: `256` · minLength: `1` · example: `"main"`
    - `provider_account_id` (`<option>.provider_account_id`; string, required) — Provider-specific identifier of the account or namespace that owns the repository.
      - example: `"cloudflare"`
    - `provider_account_name` (`<option>.provider_account_name`; string, required) — Human-readable name of the account or namespace that owns the repository.
      - example: `"Cloudflare"`
    - `repo_id` (`<option>.repo_id`; string, required) — Provider-specific repository identifier.
      - example: `"workers-sdk"`
    - `repo_name` (`<option>.repo_name`; string, required) — Human-readable repository name.
      - example: `"workers-sdk"`
  - one of the following, each adding:
    - `builds_CreateWorkerGitRepositoryFunfettiInput` (`github`)
      - `provider_type` (`builds_CreateWorkerGitRepositoryFunfettiInput.provider_type`; string, required)
        - one of `"github"`, `"gitlab"` · example: `"github"`
    - `builds_CreateWorkerGitRepositoryFunfettiInput` (`gitlab`)
      - `provider_type` (`builds_CreateWorkerGitRepositoryFunfettiInput.provider_type`; string, required)
        - one of `"github"`, `"gitlab"` · example: `"github"`
    - `builds_CreateWorkerGitRepositoryGrantInput` (`gitlab_internal`)
      - `grant_id` (`builds_CreateWorkerGitRepositoryGrantInput.grant_id`; string, required) — Grant ID required for grant-backed providers
        - minLength: `1` · example: `"grant-123"`
      - `provider_type` (`builds_CreateWorkerGitRepositoryGrantInput.provider_type`; string, required)
        - one of `"gitlab_internal"`, `"origin"` · example: `"gitlab_internal"`
    - `builds_CreateWorkerGitRepositoryGrantInput` (`origin`)
      - `grant_id` (`builds_CreateWorkerGitRepositoryGrantInput.grant_id`; string, required) — Grant ID required for grant-backed providers
        - minLength: `1` · example: `"grant-123"`
      - `provider_type` (`builds_CreateWorkerGitRepositoryGrantInput.provider_type`; string, required)
        - one of `"gitlab_internal"`, `"origin"` · example: `"gitlab_internal"`
  - discriminator: `provider_type`
- `previews_base_config` (`createWorkerBuild.previews_base_config`; object, required) — Build and deploy settings when creating a Worker build configuration
  - `build_command` (`createWorkerBuild.previews_base_config.build_command`; string, required) — Command to build the Worker.
    - example: `"npm run build"`
  - `build_token_uuid` (`createWorkerBuild.previews_base_config.build_token_uuid`; string, required) — UUID of the build token used when deploying the Worker.
    - format: `uuid`
  - `deploy_command` (`createWorkerBuild.previews_base_config.deploy_command`; string, required) — Command to deploy the Worker.
    - example: `"npx wrangler deploy"`
  - `build_caching_enabled` (`createWorkerBuild.previews_base_config.build_caching_enabled`; boolean, optional) — Whether builds reuse cached dependencies and build artifacts.
    - default: `true` · example: `true`
  - `environment_variables` (`createWorkerBuild.previews_base_config.environment_variables`; map of object, optional) — Map of environment-variable names to build-time values. Names must begin with a letter or underscore and contain only letters, numbers, and underscores.
    - example: `{"API_KEY":{"is_secret":true,"value":"secret-key"},"NODE_ENV":{"is_secret":false,"value":"production"}}`
  - `path_excludes` (`createWorkerBuild.previews_base_config.path_excludes`; array of string, optional) — Path patterns that must not start builds.
    - example: `["*.md"]`
  - `path_includes` (`createWorkerBuild.previews_base_config.path_includes`; array of string, optional) — Path patterns that can start builds.
    - default: `["*"]` · example: `["*"]`
  - `root_directory` (`createWorkerBuild.previews_base_config.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
    - default: `"/"` · example: `"/"`
- `previews_enabled` (`createWorkerBuild.previews_enabled`; boolean, required) — Whether Previews are enabled for this Worker
  - example: `false`
- `production_settings` (`createWorkerBuild.production_settings`; object, required) — Build and deploy settings when creating a Worker build configuration
  - `build_command` (`createWorkerBuild.production_settings.build_command`; string, required) — Command to build the Worker.
    - example: `"npm run build"`
  - `build_token_uuid` (`createWorkerBuild.production_settings.build_token_uuid`; string, required) — UUID of the build token used when deploying the Worker.
    - format: `uuid`
  - `deploy_command` (`createWorkerBuild.production_settings.deploy_command`; string, required) — Command to deploy the Worker.
    - example: `"npx wrangler deploy"`
  - `build_caching_enabled` (`createWorkerBuild.production_settings.build_caching_enabled`; boolean, optional) — Whether builds reuse cached dependencies and build artifacts.
    - default: `true` · example: `true`
  - `environment_variables` (`createWorkerBuild.production_settings.environment_variables`; map of object, optional) — Map of environment-variable names to build-time values. Names must begin with a letter or underscore and contain only letters, numbers, and underscores.
    - example: `{"API_KEY":{"is_secret":true,"value":"secret-key"},"NODE_ENV":{"is_secret":false,"value":"production"}}`
  - `path_excludes` (`createWorkerBuild.production_settings.path_excludes`; array of string, optional) — Path patterns that must not start builds.
    - example: `["*.md"]`
  - `path_includes` (`createWorkerBuild.production_settings.path_includes`; array of string, optional) — Path patterns that can start builds.
    - default: `["*"]` · example: `["*"]`
  - `root_directory` (`createWorkerBuild.production_settings.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
    - default: `"/"` · example: `"/"`
- `script_tag` (`createWorkerBuild.script_tag`; string, required) — System-generated tag of the Worker. This is not the Worker name.
  - example: `"0123456789abcdef0123456789abcdef"`

## Example request

```json
{
  "git_repository": {
    "branch": "main",
    "provider_account_id": "cloudflare",
    "provider_account_name": "Cloudflare",
    "provider_type": "github",
    "repo_id": "workers-sdk",
    "repo_name": "workers-sdk"
  },
  "previews_base_config": {
    "build_caching_enabled": true,
    "build_command": "npm run build",
    "build_token_uuid": "4b1e4d0f-6f2a-4c9d-9a3b-7c5e2f8a1d64",
    "deploy_command": "npx wrangler preview",
    "environment_variables": {},
    "path_excludes": [
      "*.md"
    ],
    "path_includes": [
      "*"
    ],
    "root_directory": "/"
  },
  "previews_enabled": true,
  "production_settings": {
    "build_caching_enabled": true,
    "build_command": "npm run build",
    "build_token_uuid": "4b1e4d0f-6f2a-4c9d-9a3b-7c5e2f8a1d64",
    "deploy_command": "npx wrangler deploy",
    "environment_variables": {},
    "path_excludes": [
      "*.md"
    ],
    "path_includes": [
      "*"
    ],
    "root_directory": "/"
  },
  "script_tag": "my-worker"
}
```

## Code samples

### cf CLI

```cf
cf builds workers create <script-tag> \
    --git-repository-branch <git-repository-branch> \
    --git-repository-provider-account-id <git-repository-provider-account-id> \
    --git-repository-provider-account-name <git-repository-provider-account-name> \
    --git-repository-provider-type <git-repository-provider-type> \
    --git-repository-repo-id <git-repository-repo-id> \
    --git-repository-repo-name <git-repository-repo-name> \
    --previews-base-config-build-command <previews-base-config-build-command> \
    --previews-base-config-build-token-uuid <previews-base-config-build-token-uuid> \
    --previews-base-config-deploy-command <previews-base-config-deploy-command> \
    --previews-enabled \
    --production-settings-build-command <production-settings-build-command> \
    --production-settings-build-token-uuid <production-settings-build-token-uuid> \
    --production-settings-deploy-command <production-settings-deploy-command>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/workers \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"git_repository":{"branch":"main","provider_account_id":"cloudflare","provider_account_name":"Cloudflare","provider_type":"github","repo_id":"workers-sdk","repo_name":"workers-sdk"},"previews_base_config":{"build_caching_enabled":true,"build_command":"npm run build","build_token_uuid":"4b1e4d0f-6f2a-4c9d-9a3b-7c5e2f8a1d64","deploy_command":"npx wrangler preview","environment_variables":{},"path_excludes":["*.md"],"path_includes":["*"],"root_directory":"/"},"previews_enabled":true,"production_settings":{"build_caching_enabled":true,"build_command":"npm run build","build_token_uuid":"4b1e4d0f-6f2a-4c9d-9a3b-7c5e2f8a1d64","deploy_command":"npx wrangler deploy","environment_variables":{},"path_excludes":["*.md"],"path_includes":["*"],"root_directory":"/"},"script_tag":"my-worker"}'
```

## Responses

### 201

Worker build configuration created successfully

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

- `errors` (`createWorkerBuild.response.201.errors`; array of object, required)
  - `message` (`createWorkerBuild.response.201.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`createWorkerBuild.response.201.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`createWorkerBuild.response.201.messages`; array of string, required)
- `result` (`createWorkerBuild.response.201.result`; object, required) — Worker build configuration including git repository linkage, production settings, and Preview settings
  - `git_repository` (`createWorkerBuild.response.201.result.git_repository`; object, optional) — Git repository details linked to a Worker script build configuration
    - `branch` (`createWorkerBuild.response.201.result.git_repository.branch`; string, optional) — Git branch to watch for builds
      - maxLength: `256` · minLength: `1` · example: `"main"`
    - `grant_id` (`createWorkerBuild.response.201.result.git_repository.grant_id`; string, optional, nullable) — Internal grant ID for GitLab internal integrations
    - `provider_account_id` (`createWorkerBuild.response.201.result.git_repository.provider_account_id`; string, optional) — Provider-specific identifier of the account or namespace that owns the repository.
      - example: `"cloudflare"`
    - `provider_account_name` (`createWorkerBuild.response.201.result.git_repository.provider_account_name`; string, optional) — Human-readable name of the account or namespace that owns the repository.
      - example: `"Cloudflare"`
    - `provider_type` (`createWorkerBuild.response.201.result.git_repository.provider_type`; string, optional) — Source control provider.
      - one of `"github"`, `"gitlab"`, `"gitlab_internal"`, `"origin"` · example: `"github"`
    - `repo_id` (`createWorkerBuild.response.201.result.git_repository.repo_id`; string, optional) — Provider-specific repository identifier.
      - example: `"workers-sdk"`
    - `repo_name` (`createWorkerBuild.response.201.result.git_repository.repo_name`; string, optional) — Human-readable repository name.
      - example: `"workers-sdk"`
  - `previews_base_config` (`createWorkerBuild.response.201.result.previews_base_config`; object, optional) — Build and deploy settings for a Worker script environment
    - `build_caching_enabled` (`createWorkerBuild.response.201.result.previews_base_config.build_caching_enabled`; boolean, optional) — Whether builds reuse cached dependencies and build artifacts.
      - default: `false` · example: `false`
    - `build_command` (`createWorkerBuild.response.201.result.previews_base_config.build_command`; string, optional) — Command to build the Worker.
      - example: `"npm run build"`
    - `build_token_uuid` (`createWorkerBuild.response.201.result.previews_base_config.build_token_uuid`; string, optional) — UUID of the build token used when deploying the Worker.
      - format: `uuid`
    - `deploy_command` (`createWorkerBuild.response.201.result.previews_base_config.deploy_command`; string, optional) — Command to deploy the Worker.
      - example: `"npx wrangler deploy"`
    - `environment_variables` (`createWorkerBuild.response.201.result.previews_base_config.environment_variables`; map of object, optional)
      - example: `{"API_KEY":{"created_on":"2023-01-01T00:00:00Z","is_secret":true,"value":null},"NODE_ENV":{"created_on":"2023-01-01T00:00:00Z","is_secret":false,"value":"production"}}`
    - `path_excludes` (`createWorkerBuild.response.201.result.previews_base_config.path_excludes`; array of string, optional) — Path patterns that must not start builds.
      - example: `["*.md"]`
    - `path_includes` (`createWorkerBuild.response.201.result.previews_base_config.path_includes`; array of string, optional) — Path patterns that can start builds.
      - default: `["*"]` · example: `["*"]`
    - `proposed_deploy_command` (`createWorkerBuild.response.201.result.previews_base_config.proposed_deploy_command`; string, optional, nullable) — Deploy command proposed for migrating this Worker to Previews. Only returned on previews_base_config, and only while the Worker still has a legacy non-production trigger to migrate. Null when the existing deploy command cannot be rewritten automatically, in which case migrate_to_previews needs an explicit deploy_command.
      - example: `"npx wrangler preview"`
    - `root_directory` (`createWorkerBuild.response.201.result.previews_base_config.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
      - example: `"/"`
  - `previews_enabled` (`createWorkerBuild.response.201.result.previews_enabled`; boolean, optional) — Whether Previews are enabled for this Worker
    - example: `false`
  - `production_settings` (`createWorkerBuild.response.201.result.production_settings`; object, optional) — Build and deploy settings for a Worker script environment
    - `build_caching_enabled` (`createWorkerBuild.response.201.result.production_settings.build_caching_enabled`; boolean, optional) — Whether builds reuse cached dependencies and build artifacts.
      - default: `false` · example: `false`
    - `build_command` (`createWorkerBuild.response.201.result.production_settings.build_command`; string, optional) — Command to build the Worker.
      - example: `"npm run build"`
    - `build_token_uuid` (`createWorkerBuild.response.201.result.production_settings.build_token_uuid`; string, optional) — UUID of the build token used when deploying the Worker.
      - format: `uuid`
    - `deploy_command` (`createWorkerBuild.response.201.result.production_settings.deploy_command`; string, optional) — Command to deploy the Worker.
      - example: `"npx wrangler deploy"`
    - `environment_variables` (`createWorkerBuild.response.201.result.production_settings.environment_variables`; map of object, optional)
      - example: `{"API_KEY":{"created_on":"2023-01-01T00:00:00Z","is_secret":true,"value":null},"NODE_ENV":{"created_on":"2023-01-01T00:00:00Z","is_secret":false,"value":"production"}}`
    - `path_excludes` (`createWorkerBuild.response.201.result.production_settings.path_excludes`; array of string, optional) — Path patterns that must not start builds.
      - example: `["*.md"]`
    - `path_includes` (`createWorkerBuild.response.201.result.production_settings.path_includes`; array of string, optional) — Path patterns that can start builds.
      - default: `["*"]` · example: `["*"]`
    - `proposed_deploy_command` (`createWorkerBuild.response.201.result.production_settings.proposed_deploy_command`; string, optional, nullable) — Deploy command proposed for migrating this Worker to Previews. Only returned on previews_base_config, and only while the Worker still has a legacy non-production trigger to migrate. Null when the existing deploy command cannot be rewritten automatically, in which case migrate_to_previews needs an explicit deploy_command.
      - example: `"npx wrangler preview"`
    - `root_directory` (`createWorkerBuild.response.201.result.production_settings.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
      - example: `"/"`
  - `script_tag` (`createWorkerBuild.response.201.result.script_tag`; string, optional) — System-generated tag of the Worker. This is not the Worker name.
    - example: `"0123456789abcdef0123456789abcdef"`
- `success` (`createWorkerBuild.response.201.success`; boolean, required)
  - example: `true`
- `result_info` (`createWorkerBuild.response.201.result_info`; object, optional)
  - `count` (`createWorkerBuild.response.201.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`createWorkerBuild.response.201.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`createWorkerBuild.response.201.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`createWorkerBuild.response.201.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`createWorkerBuild.response.201.result_info.total_pages`; integer, optional)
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

- `errors` (`createWorkerBuild.response.400.errors`; array of object, required)
  - `message` (`createWorkerBuild.response.400.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`createWorkerBuild.response.400.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`createWorkerBuild.response.400.messages`; array of string, required)
  - example: `[]`
- `result` (`createWorkerBuild.response.400.result`; object, required, nullable)
- `success` (`createWorkerBuild.response.400.success`; boolean, required)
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

- `errors` (`createWorkerBuild.response.401.errors`; array of object, required)
  - `message` (`createWorkerBuild.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`createWorkerBuild.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`createWorkerBuild.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`createWorkerBuild.response.401.result`; object, required, nullable)
- `success` (`createWorkerBuild.response.401.success`; boolean, required)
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

- `errors` (`createWorkerBuild.response.404.errors`; array of object, required)
  - `message` (`createWorkerBuild.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`createWorkerBuild.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`createWorkerBuild.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`createWorkerBuild.response.404.result`; object, required, nullable)
- `success` (`createWorkerBuild.response.404.success`; boolean, required)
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

- `errors` (`createWorkerBuild.response.409.errors`; array of object, required)
  - `message` (`createWorkerBuild.response.409.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`createWorkerBuild.response.409.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`createWorkerBuild.response.409.messages`; array of string, required)
  - example: `[]`
- `result` (`createWorkerBuild.response.409.result`; object, required, nullable)
- `success` (`createWorkerBuild.response.409.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/workers/methods/create/index.md
