---
title: "Upload one part of a chunked asset upload (Customer)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload one part of a chunked asset upload (Customer)

Path: API Reference › Cloudforce One › Requests › Assets › Multipart

`PUT /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/assets/multipart/parts/{part_number}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/assets/multipart/parts/{part_number}`

Send the raw bytes of one part as the request body with a Content-Length. Every part is exactly part_size bytes except the last, which holds the remainder (part_size is at most 41943040 bytes). The body is streamed to storage. Keep the returned etag for complete.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`put_DashboardAssetMultipartPart.path.account_id`; string, required) — Account ID.
- `project_type` (`put_DashboardAssetMultipartPart.path.project_type`; string, required) — RFI project type. Valid values: threat-intelligence, incident-response, ir-emergency-response, table-top, pentest, irp, threat-hunting, cybersecurity-assessment, react-general, legal-response, soc-alerts, demo
  - one of `"threat-intelligence"`, `"incident-response"`, `"ir-emergency-response"`, `"table-top"`, `"pentest"`, `"irp"`, `"threat-hunting"`, `"cybersecurity-assessment"`, `"react-general"`, `"legal-response"`, `"soc-alerts"`, `"demo"` · example: `"threat-intelligence"`
- `request_id` (`put_DashboardAssetMultipartPart.path.request_id`; string, required) — RFI UUID
- `part_number` (`put_DashboardAssetMultipartPart.path.part_number`; integer, required) — Part number, 1 to 10000
  - maximum: `10000` · minimum: `1`

## Query parameters

- `key` (`put_DashboardAssetMultipartPart.query.key`; string, required) — Upload key returned when the upload was started.
  - minLength: `1`
- `upload_id` (`put_DashboardAssetMultipartPart.query.upload_id`; string, required) — Upload id returned when the upload was started.
  - minLength: `1`

## Request body (application/octet-stream)

Type: `string`

- format: `binary`

## Example request

```text
string
```

## Code samples

### cf CLI

```cf
cf cloudforce-one requests assets multipart upload <part-number> \
    --project-type <project-type> \
    --request-id <request-id> \
    --key <key> \
    --upload-id <upload-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/$REQUEST_ID/assets/multipart/parts/$PART_NUMBER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "key=$KEY" \
    --url-query "upload_id=$UPLOAD_ID" \
    -H 'Content-Type: application/octet-stream' \
    --data-binary @request-body
```

## Responses

### 200

Part stored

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
    "etag": "string",
    "part_number": 0
  },
  "success": true
}
```

- `errors` (`put_DashboardAssetMultipartPart.response.200.errors`; array of object, required)
  - `message` (`put_DashboardAssetMultipartPart.response.200.errors.message`; string, required)
  - `code` (`put_DashboardAssetMultipartPart.response.200.errors.code`; number, optional)
  - `expected` (`put_DashboardAssetMultipartPart.response.200.errors.expected`; string, optional)
  - `path` (`put_DashboardAssetMultipartPart.response.200.errors.path`; array of string, optional)
- `messages` (`put_DashboardAssetMultipartPart.response.200.messages`; array of object, required)
  - `message` (`put_DashboardAssetMultipartPart.response.200.messages.message`; string, required)
  - `code` (`put_DashboardAssetMultipartPart.response.200.messages.code`; number, optional)
  - `expected` (`put_DashboardAssetMultipartPart.response.200.messages.expected`; string, optional)
  - `path` (`put_DashboardAssetMultipartPart.response.200.messages.path`; array of string, optional)
- `result` (`put_DashboardAssetMultipartPart.response.200.result`; object, required)
  - `etag` (`put_DashboardAssetMultipartPart.response.200.result.etag`; string, required) — Etag of the stored part; list it in complete.
  - `part_number` (`put_DashboardAssetMultipartPart.response.200.result.part_number`; integer, required) — Part number that was stored.
- `success` (`put_DashboardAssetMultipartPart.response.200.success`; boolean, required)
  - one of `true`

### 400

Malformed part number or Content-Length, or a part shorter than planned.

### 403

The key does not belong to this request.

### 411

Content-Length is missing.

### 413

Part is longer than planned.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/assets/multipart/methods/upload/index.md
