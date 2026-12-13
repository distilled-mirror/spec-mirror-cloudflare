---
title: "Delete a snapshot"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a snapshot

Path: API Reference › Containers › Snapshots

`DELETE /accounts/{account_id}/containers/snapshots/{snapshot_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/containers/snapshots/{snapshot_id}`

Deletes a snapshot and its data from the managed registry it was saved in.
Some snapshots can't be deleted while other snapshots are built on them,
and no snapshot can be deleted while a container lazy loads it.
A large snapshot may take longer than one request to delete. The request
then answers 202 and the deletion continues on its own; repeating the
request reports its progress and can speed it up. A 404 after a 202
means the deletion finished.

Accepted token permissions (at least one required): `Workers Containers Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteSnapshot.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `snapshot_id` (`deleteSnapshot.path.snapshot_id`; string, required) — The ID of a snapshot.
  - maxLength: `128` · minLength: `1` · pattern: `^[A-Za-z0-9][A-Za-z0-9._:-]{0,127}$`

## Query parameters

- `jurisdiction` (`deleteSnapshot.query.jurisdiction`; string, optional) — The jurisdiction of the managed registry that holds the snapshot. Without it, the snapshot is deleted from the default managed registry.
  - one of `"eu"`, `"fedramp"`, `"us"`

## Code samples

### cf CLI

```cf
cf containers snapshots delete <snapshot-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/snapshots/$SNAPSHOT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

The snapshot was deleted.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "bytes_reclaimed": 0,
    "id": "string"
  }
}
```

- `errors` (`deleteSnapshot.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`deleteSnapshot.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteSnapshot.response.200.errors.message`; string, required)
  - `documentation_url` (`deleteSnapshot.response.200.errors.documentation_url`; string, optional)
  - `source` (`deleteSnapshot.response.200.errors.source`; object, optional)
    - `pointer` (`deleteSnapshot.response.200.errors.source.pointer`; string, optional)
- `messages` (`deleteSnapshot.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`deleteSnapshot.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteSnapshot.response.200.messages.message`; string, required)
  - `documentation_url` (`deleteSnapshot.response.200.messages.documentation_url`; string, optional)
  - `source` (`deleteSnapshot.response.200.messages.source`; object, optional)
    - `pointer` (`deleteSnapshot.response.200.messages.source.pointer`; string, optional)
- `success` (`deleteSnapshot.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`deleteSnapshot.response.200.result`; object, required)
  - `bytes_reclaimed` (`deleteSnapshot.response.200.result.bytes_reclaimed`; integer, required) — The bytes of snapshot data this deletion removed from the registry. Data still used by another snapshot or image is kept and not counted.
    - minimum: `0`
  - `id` (`deleteSnapshot.response.200.result.id`; string, required) — The ID of a snapshot.
    - maxLength: `128` · minLength: `1` · pattern: `^[A-Za-z0-9][A-Za-z0-9._:-]{0,127}$`

### 202

The deletion is still running and continues on its own.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "bytes_reclaimed": 0,
    "id": "string"
  }
}
```

- `errors` (`deleteSnapshot.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`deleteSnapshot.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteSnapshot.response.202.errors.message`; string, required)
  - `documentation_url` (`deleteSnapshot.response.202.errors.documentation_url`; string, optional)
  - `source` (`deleteSnapshot.response.202.errors.source`; object, optional)
    - `pointer` (`deleteSnapshot.response.202.errors.source.pointer`; string, optional)
- `messages` (`deleteSnapshot.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`deleteSnapshot.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteSnapshot.response.202.messages.message`; string, required)
  - `documentation_url` (`deleteSnapshot.response.202.messages.documentation_url`; string, optional)
  - `source` (`deleteSnapshot.response.202.messages.source`; object, optional)
    - `pointer` (`deleteSnapshot.response.202.messages.source.pointer`; string, optional)
- `success` (`deleteSnapshot.response.202.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`deleteSnapshot.response.202.result`; object, required) — The deletion is still running and continues on its own.
  - `bytes_reclaimed` (`deleteSnapshot.response.202.result.bytes_reclaimed`; integer, required) — The bytes of snapshot data this deletion has removed from the registry so far.
    - minimum: `0`
  - `id` (`deleteSnapshot.response.202.result.id`; string, required) — The ID of a snapshot.
    - maxLength: `128` · minLength: `1` · pattern: `^[A-Za-z0-9][A-Za-z0-9._:-]{0,127}$`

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

- `errors` (`deleteSnapshot.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteSnapshot.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteSnapshot.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteSnapshot.response.400.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`deleteSnapshot.response.401.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteSnapshot.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteSnapshot.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteSnapshot.response.401.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`deleteSnapshot.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteSnapshot.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteSnapshot.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteSnapshot.response.403.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`deleteSnapshot.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteSnapshot.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteSnapshot.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteSnapshot.response.404.success`; boolean, required) — Whether the API call was successful.

### 409

The snapshot has children, or a container is lazy loading it.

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

- `errors` (`deleteSnapshot.response.409.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteSnapshot.response.409.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteSnapshot.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteSnapshot.response.409.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`deleteSnapshot.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteSnapshot.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteSnapshot.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteSnapshot.response.500.success`; boolean, required) — Whether the API call was successful.


Source: https://docs.cf-api-docs.workers.dev/api/containers/snapshots/methods/delete/index.md
