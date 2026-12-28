---
title: "List snapshots"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List snapshots

Path: API Reference › Containers › Snapshots

`GET /accounts/{account_id}/containers/snapshots`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/containers/snapshots`

Lists the account's snapshots in a managed registry, by application and newest
first within each. A new snapshot can take up to a minute to appear, and a
deleted one to disappear.

Accepted token permissions (at least one required): `Workers Containers Write`, `Workers Containers Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`listSnapshots.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`

## Query parameters

- `application_id` (`listSnapshots.query.application_id`; string, optional) — Only list the snapshots of this application.
  - pattern: `^[A-Za-z0-9._-]{1,128}$`
- `per_page` (`listSnapshots.query.per_page`; integer, optional) — Maximum number of snapshots to return. Defaults to 100.
  - maximum: `1000` · minimum: `1`
- `page_token` (`listSnapshots.query.page_token`; string, optional) — Opaque token from a previous response to retrieve the next page.
- `jurisdiction` (`listSnapshots.query.jurisdiction`; string, optional) — The jurisdiction of the managed registry to list. Without it, the default managed registry is listed.
  - one of `"eu"`, `"fedramp"`, `"us"`

## Code samples

### cf CLI

```cf
cf containers snapshots list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/snapshots \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

A page of the account's snapshots.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "application_id": "string",
      "blob_size_bytes": 0,
      "created_at": "2021-04-01T12:32:41.488Z",
      "dir_id": "string",
      "id": "string",
      "image_digest": "string",
      "image_ref": "string",
      "parent_snapshot_id": "string",
      "snapshot_type": "rootfs"
    }
  ],
  "result_info": {
    "next_page_token": "string",
    "page_token": "string",
    "per_page": 0
  }
}
```

- `errors` (`listSnapshots.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`listSnapshots.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`listSnapshots.response.200.errors.message`; string, required)
  - `documentation_url` (`listSnapshots.response.200.errors.documentation_url`; string, optional)
  - `source` (`listSnapshots.response.200.errors.source`; object, optional)
    - `pointer` (`listSnapshots.response.200.errors.source.pointer`; string, optional)
- `messages` (`listSnapshots.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`listSnapshots.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`listSnapshots.response.200.messages.message`; string, required)
  - `documentation_url` (`listSnapshots.response.200.messages.documentation_url`; string, optional)
  - `source` (`listSnapshots.response.200.messages.source`; object, optional)
    - `pointer` (`listSnapshots.response.200.messages.source.pointer`; string, optional)
- `success` (`listSnapshots.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`listSnapshots.response.200.result`; array of object, required) — A page of snapshots.
  - `application_id` (`listSnapshots.response.200.result.application_id`; string, required) — An Application ID represents an identifier of an application.
  - `blob_size_bytes` (`listSnapshots.response.200.result.blob_size_bytes`; integer, required) — The size of the snapshot's own data, without its parents.
    - minimum: `0`
  - `created_at` (`listSnapshots.response.200.result.created_at`; string, required) — When the snapshot was created, to the second.
    - example: `"2021-04-01T12:32:41.488Z"`
  - `dir_id` (`listSnapshots.response.200.result.dir_id`; string, required, nullable) — The directory a directory snapshot is of. Null for a rootfs snapshot.
  - `id` (`listSnapshots.response.200.result.id`; string, required) — The ID of a snapshot.
    - maxLength: `128` · minLength: `1` · pattern: `^[A-Za-z0-9][A-Za-z0-9._:-]{0,127}$`
  - `image_digest` (`listSnapshots.response.200.result.image_digest`; string, required, nullable) — The digest of the image a rootfs snapshot was taken from. Null for a directory snapshot.
  - `image_ref` (`listSnapshots.response.200.result.image_ref`; string, required, nullable) — The image a rootfs snapshot was taken from. Null for a directory snapshot.
  - `parent_snapshot_id` (`listSnapshots.response.200.result.parent_snapshot_id`; string, required, nullable) — The snapshot this one is built on. Restoring it also needs its parent. Null for the first snapshot of a chain.
  - `snapshot_type` (`listSnapshots.response.200.result.snapshot_type`; string, required) — A snapshot of a container's root filesystem, or of one of its directories.
    - one of `"rootfs"`, `"directory"`
- `result_info` (`listSnapshots.response.200.result_info`; object, required) — Cursor pagination details for a v4 API list response.
  - `next_page_token` (`listSnapshots.response.200.result_info.next_page_token`; string, optional) — The token to use to retrieve the next page of results.
  - `page_token` (`listSnapshots.response.200.result_info.page_token`; string, optional) — The page token sent in the request.
  - `per_page` (`listSnapshots.response.200.result_info.per_page`; integer, optional) — The number of items per page requested.

### 400

Bad Request that contains a specific constant code and details object about the error.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": true
}
```

- `errors` (`listSnapshots.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`listSnapshots.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`listSnapshots.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`listSnapshots.response.400.success`; boolean, required) — Whether the API call was successful.

### 401

Unauthorized.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": true
}
```

- `errors` (`listSnapshots.response.401.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`listSnapshots.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`listSnapshots.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`listSnapshots.response.401.success`; boolean, required) — Whether the API call was successful.

### 403

The account does not have the required capability for this operation.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": true
}
```

- `errors` (`listSnapshots.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`listSnapshots.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`listSnapshots.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`listSnapshots.response.403.success`; boolean, required) — Whether the API call was successful.

### 500

An internal error has occurred.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": true
}
```

- `errors` (`listSnapshots.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`listSnapshots.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`listSnapshots.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`listSnapshots.response.500.success`; boolean, required) — Whether the API call was successful.

### 503

The account's snapshots are still being indexed. Retry later.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": true
}
```

- `errors` (`listSnapshots.response.503.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`listSnapshots.response.503.messages`; array of object, required)
  - example: `[]`
- `result` (`listSnapshots.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`listSnapshots.response.503.success`; boolean, required) — Whether the API call was successful.


Source: https://docs.cf-api-docs.workers.dev/api/containers/snapshots/methods/list/index.md
