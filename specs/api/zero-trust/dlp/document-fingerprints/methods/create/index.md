---
title: "Creates a new document fingerprint."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Creates a new document fingerprint.

Path: API Reference › Zero Trust › DLP › Document Fingerprints

`POST /accounts/{account_id}/dlp/document_fingerprints`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/document_fingerprints`

Creates a new document fingerprint for DLP scanning. Document fingerprints detect documents that are structurally similar to the uploaded sample.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-document-fingerprints-create.path.account_id`; string, required)

## Request body

_Required._

Attributes of the new document fingerprint.

- `match_percent` (`dlp-document-fingerprints-create.match_percent`; integer, required)
  - format: `int32`
- `name` (`dlp-document-fingerprints-create.name`; string, required)
- `description` (`dlp-document-fingerprints-create.description`; string, optional)
  - default: `""`

## Example request

```json
{
  "description": "",
  "match_percent": 0,
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp document-fingerprints create \
    --match-percent <match-percent> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/document_fingerprints \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"match_percent":0,"name":"<name>"}'
```

## Responses

### 200

Document fingerprint created successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "description": "",
    "entry_id": "31513983-613b-4481-b270-ae929f358bae",
    "file_name": "string",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "match_percent": 0,
    "name": "string",
    "status": "empty",
    "updated_at": "2019-08-24T14:15:22Z",
    "version": 0
  }
}
```

- `errors` (`dlp-document-fingerprints-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-document-fingerprints-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-document-fingerprints-create.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-document-fingerprints-create.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-document-fingerprints-create.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-document-fingerprints-create.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-document-fingerprints-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-document-fingerprints-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-document-fingerprints-create.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-document-fingerprints-create.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-document-fingerprints-create.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-document-fingerprints-create.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-document-fingerprints-create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-document-fingerprints-create.response.200.result`; object, optional)
  - `created_at` (`dlp-document-fingerprints-create.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `description` (`dlp-document-fingerprints-create.response.200.result.description`; string, required)
    - default: `""`
  - `entry_id` (`dlp-document-fingerprints-create.response.200.result.entry_id`; string, required)
    - format: `uuid`
  - `id` (`dlp-document-fingerprints-create.response.200.result.id`; string, required)
    - format: `uuid`
  - `match_percent` (`dlp-document-fingerprints-create.response.200.result.match_percent`; integer, required)
    - format: `int32`
  - `name` (`dlp-document-fingerprints-create.response.200.result.name`; string, required)
  - `status` (`dlp-document-fingerprints-create.response.200.result.status`; string, required)
    - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
  - `updated_at` (`dlp-document-fingerprints-create.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `file_name` (`dlp-document-fingerprints-create.response.200.result.file_name`; string, optional, nullable)
  - `version` (`dlp-document-fingerprints-create.response.200.result.version`; integer, optional, nullable)
    - format: `int64`

### 4XX

Document fingerprint creation failed.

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

- `errors` (`dlp-document-fingerprints-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-document-fingerprints-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-document-fingerprints-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-document-fingerprints-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/document-fingerprints/methods/create/index.md
