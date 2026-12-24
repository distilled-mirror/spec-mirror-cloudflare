---
title: "Start a chunked asset upload (Customer)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Start a chunked asset upload (Customer)

Path: API Reference › Cloudforce One › Requests › Assets › Multipart

`POST /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/assets/multipart`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/assets/multipart`

Starts a multipart upload for a file too large for a single request. Returns the upload id, key and part plan: send `part_count` parts of `part_size` bytes (the last may be smaller) to the parts endpoint, then complete.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_DashboardAssetMultipartCreate.path.account_id`; string, required) — Account ID.
- `project_type` (`post_DashboardAssetMultipartCreate.path.project_type`; string, required) — RFI project type. Valid values: threat-intelligence, incident-response, ir-emergency-response, table-top, pentest, irp, threat-hunting, cybersecurity-assessment, react-general, legal-response, soc-alerts, demo
  - one of `"threat-intelligence"`, `"incident-response"`, `"ir-emergency-response"`, `"table-top"`, `"pentest"`, `"irp"`, `"threat-hunting"`, `"cybersecurity-assessment"`, `"react-general"`, `"legal-response"`, `"soc-alerts"`, `"demo"` · example: `"threat-intelligence"`
- `request_id` (`post_DashboardAssetMultipartCreate.path.request_id`; string, required) — RFI UUID

## Request body

- `content_type` (`post_DashboardAssetMultipartCreate.content_type`; string, required) — MIME type of the file.
  - one of `"image/jpeg"`, `"image/png"`, `"image/gif"`, `"application/pdf"`, `"text/plain"`, `"application/msword"`, `"application/vnd.openxmlformats-officedocument.wordprocessingml.document"`, `"application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"`, `"application/toml"`, `"text/x-toml"`, `"application/json"`, `"text/yaml"`, `"application/yaml"`, `"text/x-yaml"`, `"application/zip"`, `"application/x-zip-compressed"`, `"text/csv"`, `"application/octet-stream"`
- `file_name` (`post_DashboardAssetMultipartCreate.file_name`; string, required) — Original file name, shown on the request.
  - maxLength: `255` · minLength: `1`
- `file_size` (`post_DashboardAssetMultipartCreate.file_size`; integer, required) — Exact size of the whole file, in bytes.
  - minimum: `0`

## Example request

```json
{
  "content_type": "image/jpeg",
  "file_name": "string",
  "file_size": 0
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one requests assets multipart create <request-id> \
    --project-type <project-type> \
    --content-type <content-type> \
    --file-name <file-name> \
    --file-size <file-size>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/$REQUEST_ID/assets/multipart \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"content_type":"image/jpeg","file_name":"<file_name>","file_size":0}'
```

## Responses

### 200

Upload started

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "expected": "string",
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "messages": [
    {
      "code": 0,
      "expected": "string",
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "result": {
    "id": "string",
    "key": "string",
    "part_count": 0,
    "part_size": 0,
    "upload_id": "string"
  },
  "success": true
}
```

- `errors` (`post_DashboardAssetMultipartCreate.response.200.errors`; array of object, required)
  - `message` (`post_DashboardAssetMultipartCreate.response.200.errors.message`; string, required)
  - `code` (`post_DashboardAssetMultipartCreate.response.200.errors.code`; number, optional)
  - `expected` (`post_DashboardAssetMultipartCreate.response.200.errors.expected`; string, optional)
  - `path` (`post_DashboardAssetMultipartCreate.response.200.errors.path`; array of string, optional)
- `messages` (`post_DashboardAssetMultipartCreate.response.200.messages`; array of object, required)
  - `message` (`post_DashboardAssetMultipartCreate.response.200.messages.message`; string, required)
  - `code` (`post_DashboardAssetMultipartCreate.response.200.messages.code`; number, optional)
  - `expected` (`post_DashboardAssetMultipartCreate.response.200.messages.expected`; string, optional)
  - `path` (`post_DashboardAssetMultipartCreate.response.200.messages.path`; array of string, optional)
- `result` (`post_DashboardAssetMultipartCreate.response.200.result`; object, required)
  - `id` (`post_DashboardAssetMultipartCreate.response.200.result.id`; string, required) — Upload id (same as upload_id).
  - `key` (`post_DashboardAssetMultipartCreate.response.200.result.key`; string, required) — Opaque upload key; send it with every part, complete and abort.
  - `part_count` (`post_DashboardAssetMultipartCreate.response.200.result.part_count`; integer, required) — Number of parts to send.
  - `part_size` (`post_DashboardAssetMultipartCreate.response.200.result.part_size`; integer, required) — Bytes in every part except the last.
  - `upload_id` (`post_DashboardAssetMultipartCreate.response.200.result.upload_id`; string, required) — Upload id; send it with every part, complete and abort.
- `success` (`post_DashboardAssetMultipartCreate.response.200.success`; boolean, required)
  - one of `true`

### 404

RFI request not found for this account.

### 413

Declared file size is over the configured maximum.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/assets/multipart/methods/create/index.md
