---
title: "Get a snapshot"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a snapshot

Path: API Reference › Containers › Snapshots

`GET /accounts/{account_id}/containers/snapshots/{snapshot_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/containers/snapshots/{snapshot_id}`

Returns a snapshot from the managed registry it was saved in.

Accepted token permissions (at least one required): `Workers Containers Write`, `Workers Containers Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getSnapshot.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `snapshot_id` (`getSnapshot.path.snapshot_id`; string, required) — The ID of a snapshot.
  - maxLength: `128` · minLength: `1` · pattern: `^[A-Za-z0-9][A-Za-z0-9._:-]{0,127}$`

## Query parameters

- `jurisdiction` (`getSnapshot.query.jurisdiction`; string, optional) — The jurisdiction of the managed registry that holds the snapshot. Without it, the default managed registry is read.
  - one of `"eu"`, `"fedramp"`, `"us"`

## Code samples

### cf CLI

```cf
cf containers snapshots get <snapshot-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/snapshots/$SNAPSHOT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

The snapshot.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
}
```

- `errors` (`getSnapshot.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`getSnapshot.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`getSnapshot.response.200.errors.message`; string, required)
  - `documentation_url` (`getSnapshot.response.200.errors.documentation_url`; string, optional)
  - `source` (`getSnapshot.response.200.errors.source`; object, optional)
    - `pointer` (`getSnapshot.response.200.errors.source.pointer`; string, optional)
- `messages` (`getSnapshot.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`getSnapshot.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`getSnapshot.response.200.messages.message`; string, required)
  - `documentation_url` (`getSnapshot.response.200.messages.documentation_url`; string, optional)
  - `source` (`getSnapshot.response.200.messages.source`; object, optional)
    - `pointer` (`getSnapshot.response.200.messages.source.pointer`; string, optional)
- `success` (`getSnapshot.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`getSnapshot.response.200.result`; object, required)
  - `application_id` (`getSnapshot.response.200.result.application_id`; string, required) — An Application ID represents an identifier of an application.
  - `blob_size_bytes` (`getSnapshot.response.200.result.blob_size_bytes`; integer, required) — The size of the snapshot's own data, without its parents.
    - minimum: `0`
  - `created_at` (`getSnapshot.response.200.result.created_at`; string, required) — When the snapshot was created, to the second.
    - example: `"2021-04-01T12:32:41.488Z"`
  - `dir_id` (`getSnapshot.response.200.result.dir_id`; string, required, nullable) — The directory a directory snapshot is of. Null for a rootfs snapshot.
  - `id` (`getSnapshot.response.200.result.id`; string, required) — The ID of a snapshot.
    - maxLength: `128` · minLength: `1` · pattern: `^[A-Za-z0-9][A-Za-z0-9._:-]{0,127}$`
  - `image_digest` (`getSnapshot.response.200.result.image_digest`; string, required, nullable) — The digest of the image a rootfs snapshot was taken from. Null for a directory snapshot.
  - `image_ref` (`getSnapshot.response.200.result.image_ref`; string, required, nullable) — The image a rootfs snapshot was taken from. Null for a directory snapshot.
  - `parent_snapshot_id` (`getSnapshot.response.200.result.parent_snapshot_id`; string, required, nullable) — The snapshot this one is built on. Restoring it also needs its parent. Null for the first snapshot of a chain.
  - `snapshot_type` (`getSnapshot.response.200.result.snapshot_type`; string, required) — A snapshot of a container's root filesystem, or of one of its directories.
    - one of `"rootfs"`, `"directory"`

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

- `errors` (`getSnapshot.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getSnapshot.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`getSnapshot.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`getSnapshot.response.400.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`getSnapshot.response.401.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getSnapshot.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`getSnapshot.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`getSnapshot.response.401.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`getSnapshot.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getSnapshot.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`getSnapshot.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`getSnapshot.response.403.success`; boolean, required) — Whether the API call was successful.

### 404

The snapshot does not exist.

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

- `errors` (`getSnapshot.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getSnapshot.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`getSnapshot.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`getSnapshot.response.404.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`getSnapshot.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getSnapshot.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`getSnapshot.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`getSnapshot.response.500.success`; boolean, required) — Whether the API call was successful.


Source: https://docs.cf-api-docs.workers.dev/api/containers/snapshots/methods/get/index.md
