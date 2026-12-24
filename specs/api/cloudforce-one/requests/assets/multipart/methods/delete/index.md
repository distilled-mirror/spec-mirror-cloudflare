---
title: "Abort a chunked asset upload (Customer)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Abort a chunked asset upload (Customer)

Path: API Reference › Cloudforce One › Requests › Assets › Multipart

`POST /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/assets/multipart/abort`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/assets/multipart/abort`

Discards an unfinished multipart upload and any parts already sent.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_DashboardAssetMultipartAbort.path.account_id`; string, required) — Account ID.
- `project_type` (`post_DashboardAssetMultipartAbort.path.project_type`; string, required) — RFI project type. Valid values: threat-intelligence, incident-response, ir-emergency-response, table-top, pentest, irp, threat-hunting, cybersecurity-assessment, react-general, legal-response, soc-alerts, demo
  - one of `"threat-intelligence"`, `"incident-response"`, `"ir-emergency-response"`, `"table-top"`, `"pentest"`, `"irp"`, `"threat-hunting"`, `"cybersecurity-assessment"`, `"react-general"`, `"legal-response"`, `"soc-alerts"`, `"demo"` · example: `"threat-intelligence"`
- `request_id` (`post_DashboardAssetMultipartAbort.path.request_id`; string, required) — RFI UUID

## Request body

- `key` (`post_DashboardAssetMultipartAbort.key`; string, required) — Upload key returned when the upload was started.
  - minLength: `1`
- `upload_id` (`post_DashboardAssetMultipartAbort.upload_id`; string, required) — Upload id returned when the upload was started.
  - minLength: `1`

## Example request

```json
{
  "key": "string",
  "upload_id": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one requests assets multipart delete <request-id> \
    --project-type <project-type> \
    --key <key> \
    --upload-id <upload-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/$REQUEST_ID/assets/multipart/abort \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"key":"<key>","upload_id":"<upload_id>"}'
```

## Responses

### 200

Upload aborted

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
    "aborted": true
  },
  "success": true
}
```

- `errors` (`post_DashboardAssetMultipartAbort.response.200.errors`; array of object, required)
  - `message` (`post_DashboardAssetMultipartAbort.response.200.errors.message`; string, required)
  - `code` (`post_DashboardAssetMultipartAbort.response.200.errors.code`; number, optional)
  - `expected` (`post_DashboardAssetMultipartAbort.response.200.errors.expected`; string, optional)
  - `path` (`post_DashboardAssetMultipartAbort.response.200.errors.path`; array of string, optional)
- `messages` (`post_DashboardAssetMultipartAbort.response.200.messages`; array of object, required)
  - `message` (`post_DashboardAssetMultipartAbort.response.200.messages.message`; string, required)
  - `code` (`post_DashboardAssetMultipartAbort.response.200.messages.code`; number, optional)
  - `expected` (`post_DashboardAssetMultipartAbort.response.200.messages.expected`; string, optional)
  - `path` (`post_DashboardAssetMultipartAbort.response.200.messages.path`; array of string, optional)
- `result` (`post_DashboardAssetMultipartAbort.response.200.result`; object, required)
  - `aborted` (`post_DashboardAssetMultipartAbort.response.200.result.aborted`; boolean, required) — The upload and its parts were discarded.
    - one of `true`
- `success` (`post_DashboardAssetMultipartAbort.response.200.success`; boolean, required)
  - one of `true`

### 403

The key does not belong to this request.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/assets/multipart/methods/delete/index.md
