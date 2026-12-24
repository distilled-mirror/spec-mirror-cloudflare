---
title: "Complete a chunked asset upload (Customer)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Complete a chunked asset upload (Customer)

Path: API Reference › Cloudforce One › Requests › Assets › Multipart

`POST /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/assets/multipart/complete`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/assets/multipart/complete`

Joins the uploaded parts and records the file as an asset on the request. Size, name and type are taken from what was stored. Safe to retry with the same body: a retry returns the same asset.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_DashboardAssetMultipartComplete.path.account_id`; string, required) — Account ID.
- `project_type` (`post_DashboardAssetMultipartComplete.path.project_type`; string, required) — RFI project type. Valid values: threat-intelligence, incident-response, ir-emergency-response, table-top, pentest, irp, threat-hunting, cybersecurity-assessment, react-general, legal-response, soc-alerts, demo
  - one of `"threat-intelligence"`, `"incident-response"`, `"ir-emergency-response"`, `"table-top"`, `"pentest"`, `"irp"`, `"threat-hunting"`, `"cybersecurity-assessment"`, `"react-general"`, `"legal-response"`, `"soc-alerts"`, `"demo"` · example: `"threat-intelligence"`
- `request_id` (`post_DashboardAssetMultipartComplete.path.request_id`; string, required) — RFI UUID

## Request body

- `key` (`post_DashboardAssetMultipartComplete.key`; string, required) — Upload key returned when the upload was started.
  - minLength: `1`
- `parts` (`post_DashboardAssetMultipartComplete.parts`; array of object, required) — Every uploaded part, in part-number order.
  - `etag` (`post_DashboardAssetMultipartComplete.parts.etag`; string, required) — Etag returned when the part was uploaded.
    - minLength: `1`
  - `part_number` (`post_DashboardAssetMultipartComplete.parts.part_number`; integer, required) — Part number.
    - maximum: `10000` · minimum: `1`
- `upload_id` (`post_DashboardAssetMultipartComplete.upload_id`; string, required) — Upload id returned when the upload was started.
  - minLength: `1`
- `description` (`post_DashboardAssetMultipartComplete.description`; string, optional) — Optional description of the file.
  - maxLength: `1000`
- `metadata` (`post_DashboardAssetMultipartComplete.metadata`; map of string, optional) — Optional string key/value metadata.

## Example request

```json
{
  "description": "string",
  "key": "string",
  "metadata": {
    "property1": "string",
    "property2": "string"
  },
  "parts": [
    {
      "etag": "string",
      "part_number": 1
    }
  ],
  "upload_id": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one requests assets multipart complete <request-id> \
    --project-type <project-type> \
    --key <key> \
    --parts <parts> \
    --upload-id <upload-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/$REQUEST_ID/assets/multipart/complete \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"key":"<key>","parts":[{"etag":"<etag>","part_number":0}],"upload_id":"<upload_id>"}'
```

## Responses

### 200

Asset recorded; same shape as the single-request upload. A retry returns the same asset.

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
    "contentType": "string",
    "downloadable": true,
    "expiresAt": "string",
    "fileName": "string",
    "fileSize": 0,
    "id": "string",
    "is_cloudflare_team": true,
    "metadata": {
      "property1": "string",
      "property2": "string"
    },
    "origin": "string",
    "state": "string",
    "tlp": "clear",
    "uploadedAt": "string"
  },
  "success": true
}
```

- `errors` (`post_DashboardAssetMultipartComplete.response.200.errors`; array of object, required)
  - `message` (`post_DashboardAssetMultipartComplete.response.200.errors.message`; string, required)
  - `code` (`post_DashboardAssetMultipartComplete.response.200.errors.code`; number, optional)
  - `expected` (`post_DashboardAssetMultipartComplete.response.200.errors.expected`; string, optional)
  - `path` (`post_DashboardAssetMultipartComplete.response.200.errors.path`; array of string, optional)
- `messages` (`post_DashboardAssetMultipartComplete.response.200.messages`; array of object, required)
  - `message` (`post_DashboardAssetMultipartComplete.response.200.messages.message`; string, required)
  - `code` (`post_DashboardAssetMultipartComplete.response.200.messages.code`; number, optional)
  - `expected` (`post_DashboardAssetMultipartComplete.response.200.messages.expected`; string, optional)
  - `path` (`post_DashboardAssetMultipartComplete.response.200.messages.path`; array of string, optional)
- `result` (`post_DashboardAssetMultipartComplete.response.200.result`; object, required)
  - `contentType` (`post_DashboardAssetMultipartComplete.response.200.result.contentType`; string, required) — MIME type of the file.
  - `downloadable` (`post_DashboardAssetMultipartComplete.response.200.result.downloadable`; boolean, required) — Whether the agent may download this asset under the current policy.
  - `expiresAt` (`post_DashboardAssetMultipartComplete.response.200.result.expiresAt`; string, required, nullable) — When access to the asset expires, if ever.
  - `fileName` (`post_DashboardAssetMultipartComplete.response.200.result.fileName`; string, required) — Original file name.
  - `fileSize` (`post_DashboardAssetMultipartComplete.response.200.result.fileSize`; number, required) — Stored size in bytes.
  - `id` (`post_DashboardAssetMultipartComplete.response.200.result.id`; string, required) — Asset id.
  - `is_cloudflare_team` (`post_DashboardAssetMultipartComplete.response.200.result.is_cloudflare_team`; boolean, required) — Whether the asset was shared by the Cloudflare team; consistent with origin.
  - `origin` (`post_DashboardAssetMultipartComplete.response.200.result.origin`; string, required) — Who shared the asset: self or cloudflare.
  - `state` (`post_DashboardAssetMultipartComplete.response.200.result.state`; string, required) — Lifecycle state of the asset.
  - `tlp` (`post_DashboardAssetMultipartComplete.response.200.result.tlp`; string, required) — Traffic Light Protocol level; dashboard uploads are clear.
    - one of `"clear"`
  - `uploadedAt` (`post_DashboardAssetMultipartComplete.response.200.result.uploadedAt`; string, required) — When the asset was recorded (ISO 8601).
  - `metadata` (`post_DashboardAssetMultipartComplete.response.200.result.metadata`; map of string, optional, nullable) — String key/value metadata supplied at upload.
- `success` (`post_DashboardAssetMultipartComplete.response.200.success`; boolean, required)
  - one of `true`

### 400

The parts list does not cover every planned part exactly once.

### 403

The key does not belong to this request.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/assets/multipart/methods/complete/index.md
