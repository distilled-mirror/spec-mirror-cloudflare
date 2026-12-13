---
title: "Export a Durable Object's SQLite database"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Export a Durable Object's SQLite database

Path: API Reference › Durable Objects › Namespaces

`GET /accounts/{account_id}/workers/durable_objects/namespaces/{id}/export`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/durable_objects/namespaces/{id}/export`

Downloads a SQLite-backed Durable Object's database as a zip of main.sqlite and main.sqlite-wal, as of its last write to durable storage. If the export could not read all of the object's history, it holds the last state it could read and an INCOMPLETE.txt. Select the object by ID, or by name and jurisdiction.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`durable-objects-namespace-export.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`durable-objects-namespace-export.path.id`; string, required) — ID of the namespace.
  - example: `"5fd1cafff895419c8bcc647fc64ab8f0"`

## Query parameters

- `durable_object_id` (`durable-objects-namespace-export.query.durable_object_id`; string, optional) — The Durable Object's ID. Required unless durable_object_name is given.
  - minLength: `1`
- `durable_object_name` (`durable-objects-namespace-export.query.durable_object_name`; string, optional) — The name the Durable Object's ID was derived from.
  - minLength: `1`
- `jurisdiction` (`durable-objects-namespace-export.query.jurisdiction`; string, optional) — The jurisdiction of a Durable Object selected by name.
  - one of `"fedramp"`, `"eu"`, `"none"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/durable_objects/namespaces/$ID/export \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

A zip of the Durable Object's SQLite database and WAL.

#### Example

```text
string
```

#### Body (application/zip)

Type: `string`

- format: `binary`

### 503

Too many exports in progress; retry later.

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
  "success": false
}
```

- `errors` (`durable-objects-namespace-export.response.503.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`durable-objects-namespace-export.response.503.messages`; array of object, required)
  - example: `[]`
- `result` (`durable-objects-namespace-export.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`durable-objects-namespace-export.response.503.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Export failure.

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
  "success": false
}
```

- `errors` (`durable-objects-namespace-export.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`durable-objects-namespace-export.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`durable-objects-namespace-export.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`durable-objects-namespace-export.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/durable-objects/namespaces/methods/export/index.md
