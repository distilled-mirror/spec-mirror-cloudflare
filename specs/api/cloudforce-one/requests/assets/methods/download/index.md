---
title: "Download asset (Customer)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Download asset (Customer)

Path: API Reference › Cloudforce One › Requests › Assets

`GET /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/assets/{asset_id}/download`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/assets/{asset_id}/download`

Download a file asset from R2 storage. Customer can only download from their own account.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_DashboardAssetDownload.path.account_id`; string, required) — Account ID.
- `project_type` (`get_DashboardAssetDownload.path.project_type`; string, required) — RFI project type. Valid values: threat-intelligence, incident-response, ir-emergency-response, table-top, pentest, irp, threat-hunting, cybersecurity-assessment, react-general, legal-response, soc-alerts, demo
  - one of `"threat-intelligence"`, `"incident-response"`, `"ir-emergency-response"`, `"table-top"`, `"pentest"`, `"irp"`, `"threat-hunting"`, `"cybersecurity-assessment"`, `"react-general"`, `"legal-response"`, `"soc-alerts"`, `"demo"` · example: `"threat-intelligence"`
- `request_id` (`get_DashboardAssetDownload.path.request_id`; string, required) — RFI UUID
- `asset_id` (`get_DashboardAssetDownload.path.asset_id`; string, required) — Asset UUID

## Code samples

### cf CLI

```cf
cf cloudforce-one requests assets download <asset-id> \
    --project-type <project-type> \
    --request-id <request-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/$REQUEST_ID/assets/$ASSET_ID/download \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Asset file content

#### Example

```text
string
```

#### Body (application/octet-stream)

Type: `string`

- format: `binary`

### 404

Asset not found or not downloadable: deleted, revoked, never shared, its origin is outside the dashboard visibility policy, or (for an attachment) its parent message is unpublished or deleted.

### 410

The asset's share window has expired.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/assets/methods/download/index.md
