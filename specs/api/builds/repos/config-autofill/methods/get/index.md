---
title: "Get repository configuration autofill"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get repository configuration autofill

Path: API Reference › Builds › Repos › Config Autofill

`GET /accounts/{account_id}/builds/repos/{provider_type}/{provider_account_id}/{repo_id}/config_autofill`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/repos/{provider_type}/{provider_account_id}/{repo_id}/config_autofill`

Analyze repository for automatic configuration detection

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers CI Write`, `Workers CI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getWorkerConfigAutofill.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `provider_type` (`getWorkerConfigAutofill.path.provider_type`; string, required) — SCM provider type
  - one of `"github"`, `"gitlab"`, `"gitlab_internal"`, `"origin"` · example: `"github"`
- `provider_account_id` (`getWorkerConfigAutofill.path.provider_account_id`; string, required) — Provider-specific identifier of the account or namespace that owns the repository.
  - example: `"cloudflare"`
- `repo_id` (`getWorkerConfigAutofill.path.repo_id`; string, required) — Provider-specific repository identifier.
  - example: `"workers-sdk"`

## Query parameters

- `branch` (`getWorkerConfigAutofill.query.branch`; string, required) — Git branch name.
  - example: `"main"`
- `root_directory` (`getWorkerConfigAutofill.query.root_directory`; string, optional) — Repository directory in which build and deploy commands run.
  - example: `"/"`

## Code samples

### cf CLI

```cf
cf builds repos config-autofill get <repo-id> \
    --provider-type <provider-type> \
    --provider-account-id <provider-account-id> \
    --branch <branch>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/repos/$PROVIDER_TYPE/$PROVIDER_ACCOUNT_ID/$REPO_ID/config_autofill \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "branch=$BRANCH"
```

## Responses

### 200

Configuration autofill data retrieved successfully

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
    "config_file": "wrangler.toml",
    "default_worker_name": "my-worker",
    "deploy_tool": "cf",
    "env_worker_names": {
      "production": "my-worker-prod",
      "staging": "my-worker-staging"
    },
    "package_manager": "npm",
    "scripts": {
      "build": "npm run build",
      "test": "npm test"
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

- `errors` (`getWorkerConfigAutofill.response.200.errors`; array of object, required)
  - `message` (`getWorkerConfigAutofill.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`getWorkerConfigAutofill.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`getWorkerConfigAutofill.response.200.messages`; array of string, required)
- `result` (`getWorkerConfigAutofill.response.200.result`; object, required)
  - `config_file` (`getWorkerConfigAutofill.response.200.result.config_file`; string, optional, nullable)
    - example: `"wrangler.toml"`
  - `default_worker_name` (`getWorkerConfigAutofill.response.200.result.default_worker_name`; string, optional, nullable)
    - example: `"my-worker"`
  - `deploy_tool` (`getWorkerConfigAutofill.response.200.result.deploy_tool`; string, optional, nullable) — Deployment CLI detected in the selected root directory. A Wrangler config takes precedence. `cf` requires `cloudflare.config.ts` and a `cf` dependency or dev dependency in `package.json`.
    - one of `"cf"`, `"wrangler"`, `null` · example: `"cf"`
  - `env_worker_names` (`getWorkerConfigAutofill.response.200.result.env_worker_names`; map of string, optional, nullable)
    - example: `{"production":"my-worker-prod","staging":"my-worker-staging"}`
  - `package_manager` (`getWorkerConfigAutofill.response.200.result.package_manager`; string, optional) — Package manager inferred from repository lockfiles; defaults to npm when none is detected.
    - one of `"npm"`, `"yarn"`, `"pnpm"`, `"bun"`, `"uv"` · example: `"npm"`
  - `scripts` (`getWorkerConfigAutofill.response.200.result.scripts`; map of string, optional, nullable)
    - example: `{"build":"npm run build","test":"npm test"}`
- `success` (`getWorkerConfigAutofill.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`getWorkerConfigAutofill.response.200.result_info`; object, optional)
  - `count` (`getWorkerConfigAutofill.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`getWorkerConfigAutofill.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`getWorkerConfigAutofill.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`getWorkerConfigAutofill.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`getWorkerConfigAutofill.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`getWorkerConfigAutofill.response.401.errors`; array of object, required)
  - `message` (`getWorkerConfigAutofill.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`getWorkerConfigAutofill.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`getWorkerConfigAutofill.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`getWorkerConfigAutofill.response.401.result`; object, required, nullable)
- `success` (`getWorkerConfigAutofill.response.401.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/repos/config-autofill/methods/get/index.md
