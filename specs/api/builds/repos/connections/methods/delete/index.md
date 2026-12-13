---
title: "Delete a repository connection"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a repository connection

Path: API Reference › Builds › Repos › Connections

`DELETE /accounts/{account_id}/builds/repos/connections/{repo_connection_uuid}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/builds/repos/connections/{repo_connection_uuid}`

Delete a saved repository connection.

Accepted token permissions (at least one required): `Workers CI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteRepoConnection.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `repo_connection_uuid` (`deleteRepoConnection.path.repo_connection_uuid`; string, required) — Repository connection UUID.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf builds repos connections delete <repo-connection-uuid>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/builds/repos/connections/$REPO_CONNECTION_UUID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Operation successful

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": null,
  "success": true
}
```

- `errors` (`deleteRepoConnection.response.200.errors`; array of object, required)
  - `message` (`deleteRepoConnection.response.200.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`deleteRepoConnection.response.200.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`deleteRepoConnection.response.200.messages`; array of string, required)
- `result` (`deleteRepoConnection.response.200.result`; one of, required)
  - one of the following: `object`, `array<object>`
- `success` (`deleteRepoConnection.response.200.success`; boolean, required)
  - example: `true`
- `result_info` (`deleteRepoConnection.response.200.result_info`; object, optional)
  - `count` (`deleteRepoConnection.response.200.result_info.count`; integer, optional)
    - example: `25`
  - `page` (`deleteRepoConnection.response.200.result_info.page`; integer, optional)
    - example: `1`
  - `per_page` (`deleteRepoConnection.response.200.result_info.per_page`; integer, optional)
    - example: `50`
  - `total_count` (`deleteRepoConnection.response.200.result_info.total_count`; integer, optional)
    - example: `150`
  - `total_pages` (`deleteRepoConnection.response.200.result_info.total_pages`; integer, optional)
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

- `errors` (`deleteRepoConnection.response.401.errors`; array of object, required)
  - `message` (`deleteRepoConnection.response.401.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`deleteRepoConnection.response.401.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`deleteRepoConnection.response.401.messages`; array of string, required)
  - example: `[]`
- `result` (`deleteRepoConnection.response.401.result`; object, required, nullable)
- `success` (`deleteRepoConnection.response.401.success`; boolean, required)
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

- `errors` (`deleteRepoConnection.response.404.errors`; array of object, required)
  - `message` (`deleteRepoConnection.response.404.errors.message`; string, required)
    - example: `"Not found"`
  - `code` (`deleteRepoConnection.response.404.errors.code`; integer, optional)
    - example: `12000`
- `messages` (`deleteRepoConnection.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`deleteRepoConnection.response.404.result`; object, required, nullable)
- `success` (`deleteRepoConnection.response.404.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/builds/repos/connections/methods/delete/index.md
