---
title: "Upload asset to request (Customer)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload asset to request (Customer)

Path: API Reference › Cloudforce One › Requests › Assets

`POST /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/assets/upload`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/assets/upload`

Upload a file asset to R2 storage and associate it with a request. Customer can only upload to their own account.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_DashboardAssetUpload.path.account_id`; string, required) — Account ID.
- `project_type` (`post_DashboardAssetUpload.path.project_type`; string, required) — RFI project type. Valid values: threat-intelligence, incident-response, ir-emergency-response, table-top, pentest, irp, threat-hunting, cybersecurity-assessment, react-general, legal-response, soc-alerts, demo
  - one of `"threat-intelligence"`, `"incident-response"`, `"ir-emergency-response"`, `"table-top"`, `"pentest"`, `"irp"`, `"threat-hunting"`, `"cybersecurity-assessment"`, `"react-general"`, `"legal-response"`, `"soc-alerts"`, `"demo"` · example: `"threat-intelligence"`
- `request_id` (`post_DashboardAssetUpload.path.request_id`; string, required) — RFI UUID

## Request body (multipart/form-data)

- `description` (`post_DashboardAssetUpload.description`; string, optional) — Optional description of the asset
- `file` (`post_DashboardAssetUpload.file`; string, optional) — The file to upload (can also use 'source')
  - format: `binary`
- `metadata` (`post_DashboardAssetUpload.metadata`; string, optional) — Optional JSON string of key-value pairs (e.g., '{"key1":"value1"}')
- `source` (`post_DashboardAssetUpload.source`; string, optional) — The file to upload (can also use 'file')
  - format: `binary`

## Example request

```text
{
  "description": "string",
  "file": "<file>",
  "metadata": "string",
  "source": "<source>"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one requests assets upload <request-id> \
    --project-type <project-type>
```

## Responses

### 200

Asset uploaded successfully

#### Example

```json
{
  "properties": {
    "contentType": {
      "type": "string"
    },
    "downloadable": {
      "description": "Whether the agent may download this asset under the current policy",
      "type": "boolean"
    },
    "expiresAt": {
      "nullable": true,
      "type": "string"
    },
    "fileName": {
      "type": "string"
    },
    "fileSize": {
      "type": "number"
    },
    "id": {
      "type": "string"
    },
    "is_cloudflare_team": {
      "description": "Whether the asset was shared by the Cloudflare team (mirrors the message is_cloudflare_team flag); consistent with origin",
      "type": "boolean"
    },
    "metadata": {
      "additionalProperties": {
        "type": "string"
      },
      "nullable": true,
      "type": "object"
    },
    "origin": {
      "type": "string"
    },
    "state": {
      "type": "string"
    },
    "tlp": {
      "enum": [
        "clear"
      ],
      "type": "string"
    },
    "uploadedAt": {
      "type": "string"
    }
  },
  "type": "object"
}
```

- `properties` (`post_DashboardAssetUpload.response.200.properties`; object, required)
  - `contentType` (`post_DashboardAssetUpload.response.200.properties.contentType`; object, required)
    - `type` (`post_DashboardAssetUpload.response.200.properties.contentType.type`; string, required)
      - example: `"string"`
  - `downloadable` (`post_DashboardAssetUpload.response.200.properties.downloadable`; object, required)
    - `description` (`post_DashboardAssetUpload.response.200.properties.downloadable.description`; string, required)
      - example: `"Whether the agent may download this asset under the current policy"`
    - `type` (`post_DashboardAssetUpload.response.200.properties.downloadable.type`; string, required)
      - example: `"boolean"`
  - `expiresAt` (`post_DashboardAssetUpload.response.200.properties.expiresAt`; object, required)
    - `nullable` (`post_DashboardAssetUpload.response.200.properties.expiresAt.nullable`; boolean, required)
      - example: `true`
    - `type` (`post_DashboardAssetUpload.response.200.properties.expiresAt.type`; string, required)
      - example: `"string"`
  - `fileName` (`post_DashboardAssetUpload.response.200.properties.fileName`; object, required)
    - `type` (`post_DashboardAssetUpload.response.200.properties.fileName.type`; string, required)
      - example: `"string"`
  - `fileSize` (`post_DashboardAssetUpload.response.200.properties.fileSize`; object, required)
    - `type` (`post_DashboardAssetUpload.response.200.properties.fileSize.type`; string, required)
      - example: `"number"`
  - `id` (`post_DashboardAssetUpload.response.200.properties.id`; object, required)
    - `type` (`post_DashboardAssetUpload.response.200.properties.id.type`; string, required)
      - example: `"string"`
  - `is_cloudflare_team` (`post_DashboardAssetUpload.response.200.properties.is_cloudflare_team`; object, required)
    - `description` (`post_DashboardAssetUpload.response.200.properties.is_cloudflare_team.description`; string, required)
      - example: `"Whether the asset was shared by the Cloudflare team (mirrors the message is_cloudflare_team flag); consistent with origin"`
    - `type` (`post_DashboardAssetUpload.response.200.properties.is_cloudflare_team.type`; string, required)
      - example: `"boolean"`
  - `metadata` (`post_DashboardAssetUpload.response.200.properties.metadata`; object, required)
    - `additionalProperties` (`post_DashboardAssetUpload.response.200.properties.metadata.additionalProperties`; object, required)
      - `type` (`post_DashboardAssetUpload.response.200.properties.metadata.additionalProperties.type`; string, required)
        - example: `"string"`
    - `nullable` (`post_DashboardAssetUpload.response.200.properties.metadata.nullable`; boolean, required)
      - example: `true`
    - `type` (`post_DashboardAssetUpload.response.200.properties.metadata.type`; string, required)
      - example: `"object"`
  - `origin` (`post_DashboardAssetUpload.response.200.properties.origin`; object, required)
    - `type` (`post_DashboardAssetUpload.response.200.properties.origin.type`; string, required)
      - example: `"string"`
  - `state` (`post_DashboardAssetUpload.response.200.properties.state`; object, required)
    - `type` (`post_DashboardAssetUpload.response.200.properties.state.type`; string, required)
      - example: `"string"`
  - `tlp` (`post_DashboardAssetUpload.response.200.properties.tlp`; object, required)
    - `enum` (`post_DashboardAssetUpload.response.200.properties.tlp.enum`; array of string, required)
    - `type` (`post_DashboardAssetUpload.response.200.properties.tlp.type`; string, required)
      - example: `"string"`
  - `uploadedAt` (`post_DashboardAssetUpload.response.200.properties.uploadedAt`; object, required)
    - `type` (`post_DashboardAssetUpload.response.200.properties.uploadedAt.type`; string, required)
      - example: `"string"`
- `type` (`post_DashboardAssetUpload.response.200.type`; string, required)
  - example: `"object"`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/assets/methods/upload/index.md
