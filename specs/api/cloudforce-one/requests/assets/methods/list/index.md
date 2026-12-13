---
title: "List assets in request (Customer)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List assets in request (Customer)

Path: API Reference › Cloudforce One › Requests › Assets

`GET /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/assets/list`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}/assets/list`

List all file assets for a request. Customer can only list assets from their own account.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_DashboardAssetList.path.account_id`; string, required) — Account ID.
- `project_type` (`get_DashboardAssetList.path.project_type`; string, required) — RFI project type. Valid values: threat-intelligence, incident-response, ir-emergency-response, table-top, pentest, irp, threat-hunting, cybersecurity-assessment, react-general, legal-response, soc-alerts, demo
  - one of `"threat-intelligence"`, `"incident-response"`, `"ir-emergency-response"`, `"table-top"`, `"pentest"`, `"irp"`, `"threat-hunting"`, `"cybersecurity-assessment"`, `"react-general"`, `"legal-response"`, `"soc-alerts"`, `"demo"` · example: `"threat-intelligence"`
- `request_id` (`get_DashboardAssetList.path.request_id`; string, required) — RFI UUID

## Code samples

### cf CLI

```cf
cf cloudforce-one requests assets list \
    --project-type <project-type> \
    --request-id <request-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/$REQUEST_ID/assets/list \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Assets listed successfully

#### Example

```json
{
  "properties": {
    "assets": {
      "items": {
        "properties": {
          "description": {
            "type": "string"
          },
          "contentType": {
            "type": "string"
          },
          "downloadable": {
            "description": "Whether the agent may download this asset under the current policy (DASHBOARD_DOWNLOADABLE_ORIGINS)",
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
          },
          "uploadedBy": {
            "description": "Email of uploader (only shown for customer-uploaded assets, not admin uploads)",
            "type": "string"
          }
        },
        "type": "object"
      },
      "type": "array"
    },
    "count": {
      "type": "number"
    }
  },
  "type": "object"
}
```

- `properties` (`get_DashboardAssetList.response.200.properties`; object, required)
  - `assets` (`get_DashboardAssetList.response.200.properties.assets`; object, required)
    - `items` (`get_DashboardAssetList.response.200.properties.assets.items`; object, required)
      - `properties` (`get_DashboardAssetList.response.200.properties.assets.items.properties`; object, required)
        - `description` (`get_DashboardAssetList.response.200.properties.assets.items.properties.description`; object, required)
          - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.description.type`; string, required)
            - example: `"string"`
        - `contentType` (`get_DashboardAssetList.response.200.properties.assets.items.properties.contentType`; object, required)
          - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.contentType.type`; string, required)
            - example: `"string"`
        - `downloadable` (`get_DashboardAssetList.response.200.properties.assets.items.properties.downloadable`; object, required)
          - `description` (`get_DashboardAssetList.response.200.properties.assets.items.properties.downloadable.description`; string, required)
            - example: `"Whether the agent may download this asset under the current policy (DASHBOARD_DOWNLOADABLE_ORIGINS)"`
          - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.downloadable.type`; string, required)
            - example: `"boolean"`
        - `expiresAt` (`get_DashboardAssetList.response.200.properties.assets.items.properties.expiresAt`; object, required)
          - `nullable` (`get_DashboardAssetList.response.200.properties.assets.items.properties.expiresAt.nullable`; boolean, required)
            - example: `true`
          - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.expiresAt.type`; string, required)
            - example: `"string"`
        - `fileName` (`get_DashboardAssetList.response.200.properties.assets.items.properties.fileName`; object, required)
          - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.fileName.type`; string, required)
            - example: `"string"`
        - `fileSize` (`get_DashboardAssetList.response.200.properties.assets.items.properties.fileSize`; object, required)
          - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.fileSize.type`; string, required)
            - example: `"number"`
        - `id` (`get_DashboardAssetList.response.200.properties.assets.items.properties.id`; object, required)
          - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.id.type`; string, required)
            - example: `"string"`
        - `is_cloudflare_team` (`get_DashboardAssetList.response.200.properties.assets.items.properties.is_cloudflare_team`; object, required)
          - `description` (`get_DashboardAssetList.response.200.properties.assets.items.properties.is_cloudflare_team.description`; string, required)
            - example: `"Whether the asset was shared by the Cloudflare team (mirrors the message is_cloudflare_team flag); consistent with origin"`
          - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.is_cloudflare_team.type`; string, required)
            - example: `"boolean"`
        - `metadata` (`get_DashboardAssetList.response.200.properties.assets.items.properties.metadata`; object, required)
          - `additionalProperties` (`get_DashboardAssetList.response.200.properties.assets.items.properties.metadata.additionalProperties`; object, required)
            - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.metadata.additionalProperties.type`; string, required)
              - example: `"string"`
          - `nullable` (`get_DashboardAssetList.response.200.properties.assets.items.properties.metadata.nullable`; boolean, required)
            - example: `true`
          - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.metadata.type`; string, required)
            - example: `"object"`
        - `origin` (`get_DashboardAssetList.response.200.properties.assets.items.properties.origin`; object, required)
          - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.origin.type`; string, required)
            - example: `"string"`
        - `state` (`get_DashboardAssetList.response.200.properties.assets.items.properties.state`; object, required)
          - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.state.type`; string, required)
            - example: `"string"`
        - `tlp` (`get_DashboardAssetList.response.200.properties.assets.items.properties.tlp`; object, required)
          - `enum` (`get_DashboardAssetList.response.200.properties.assets.items.properties.tlp.enum`; array of string, required)
          - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.tlp.type`; string, required)
            - example: `"string"`
        - `uploadedAt` (`get_DashboardAssetList.response.200.properties.assets.items.properties.uploadedAt`; object, required)
          - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.uploadedAt.type`; string, required)
            - example: `"string"`
        - `uploadedBy` (`get_DashboardAssetList.response.200.properties.assets.items.properties.uploadedBy`; object, required)
          - `description` (`get_DashboardAssetList.response.200.properties.assets.items.properties.uploadedBy.description`; string, required)
            - example: `"Email of uploader (only shown for customer-uploaded assets, not admin uploads)"`
          - `type` (`get_DashboardAssetList.response.200.properties.assets.items.properties.uploadedBy.type`; string, required)
            - example: `"string"`
      - `type` (`get_DashboardAssetList.response.200.properties.assets.items.type`; string, required)
        - example: `"object"`
    - `type` (`get_DashboardAssetList.response.200.properties.assets.type`; string, required)
      - example: `"array"`
  - `count` (`get_DashboardAssetList.response.200.properties.count`; object, required)
    - `type` (`get_DashboardAssetList.response.200.properties.count.type`; string, required)
      - example: `"number"`
- `type` (`get_DashboardAssetList.response.200.type`; string, required)
  - example: `"object"`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/assets/methods/list/index.md
