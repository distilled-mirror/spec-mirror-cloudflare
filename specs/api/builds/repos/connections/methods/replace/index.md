---
title: "Create or update a repository connection"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create or update a repository connection

Path: API Reference › Builds › Repos › Connections

`PUT /accounts/{account_id}/builds/repos/connections`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/repos/connections`

Save the repository connection required by build triggers.

Accepted token permissions (at least one required): `Workers CI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`upsertRepoConnection.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`

## Request body

_Required._

- `provider_account_id` (`upsertRepoConnection.provider_account_id`; string, required) — Provider-specific identifier of the account or namespace that owns the repository.
  - example: `"cloudflare"`
- `provider_account_name` (`upsertRepoConnection.provider_account_name`; string, required) — Human-readable name of the account or namespace that owns the repository.
  - example: `"Cloudflare"`
- `provider_type` (`upsertRepoConnection.provider_type`; string, required) — Source control provider.
  - one of `"github"`, `"gitlab"`, `"gitlab_internal"`, `"origin"` · example: `"github"`
- `repo_id` (`upsertRepoConnection.repo_id`; string, required) — Provider-specific repository identifier.
  - example: `"workers-sdk"`
- `repo_name` (`upsertRepoConnection.repo_name`; string, required) — Human-readable repository name.
  - example: `"workers-sdk"`

## Example request

```json
{
  "provider_account_id": "cloudflare",
  "provider_account_name": "Cloudflare",
  "provider_type": "github",
  "repo_id": "workers-sdk",
  "repo_name": "workers-sdk"
}
```

## Code samples

### cf CLI

```cf
cf builds repos connections replace \
    --provider-account-id <provider-account-id> \
    --provider-account-name <provider-account-name> \
    --provider-type <provider-type> \
    --repo-id <repo-id> \
    --repo-name <repo-name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/repos/connections \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"provider_account_id":"cloudflare","provider_account_name":"Cloudflare","provider_type":"github","repo_id":"workers-sdk","repo_name":"workers-sdk"}'
```

## Responses

### 200

Repository connection upserted successfully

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

- `errors` (`upsertRepoConnection.response.200.errors`; array of object, required)
  - `message` (`upsertRepoConnection.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`upsertRepoConnection.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`upsertRepoConnection.response.200.messages`; array of string, required)
- `result` (`upsertRepoConnection.response.200.result`; object, required)
  - `created_on` (`upsertRepoConnection.response.200.result.created_on`; string, optional)
    - format: `date-time`
  - `deleted_on` (`upsertRepoConnection.response.200.result.deleted_on`; string, optional, nullable)
    - format: `date-time`
  - `modified_on` (`upsertRepoConnection.response.200.result.modified_on`; string, optional)
    - format: `date-time`
  - `provider_account_id` (`upsertRepoConnection.response.200.result.provider_account_id`; string, optional) — Provider-specific identifier of the account or namespace that owns the repository.
    - example: `"cloudflare"`
  - `provider_account_name` (`upsertRepoConnection.response.200.result.provider_account_name`; string, optional) — Human-readable name of the account or namespace that owns the repository.
    - example: `"Cloudflare"`
  - `provider_type` (`upsertRepoConnection.response.200.result.provider_type`; string, optional) — Source control provider.
    - one of `"github"`, `"gitlab"`, `"gitlab_internal"`, `"origin"` · example: `"github"`
  - `repo_connection_uuid` (`upsertRepoConnection.response.200.result.repo_connection_uuid`; string, optional) — Repository connection UUID.
    - format: `uuid`
  - `repo_id` (`upsertRepoConnection.response.200.result.repo_id`; string, optional) — Provider-specific repository identifier.
    - example: `"workers-sdk"`
  - `repo_name` (`upsertRepoConnection.response.200.result.repo_name`; string, optional) — Human-readable repository name.
    - example: `"workers-sdk"`
- `success` (`upsertRepoConnection.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`upsertRepoConnection.response.200.result_info`; object, optional)
  - `count` (`upsertRepoConnection.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`upsertRepoConnection.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`upsertRepoConnection.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`upsertRepoConnection.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`upsertRepoConnection.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`upsertRepoConnection.response.401.errors`; array of object, required)
  - `message` (`upsertRepoConnection.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`upsertRepoConnection.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`upsertRepoConnection.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`upsertRepoConnection.response.401.result`; object, required, nullable)
- `success` (`upsertRepoConnection.response.401.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/repos/connections/methods/replace/index.md
