---
title: "Get request constants"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get request constants

Path: API Reference › Cloudforce One › Requests › Constants

`GET /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/constants`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/constants`

Returns available priorities, statuses, and TLP levels for request workflows

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_RequestConstants.path.account_id`; string, required) — Account ID
- `project_type` (`get_RequestConstants.path.project_type`; string, required) — Project type
  - one of `"threat-intelligence"`, `"incident-response"`, `"ir-emergency-response"`, `"table-top"`, `"pentest"`, `"irp"`, `"threat-hunting"`, `"cybersecurity-assessment"`, `"react-general"`, `"legal-response"`, `"soc-alerts"`, `"demo"`

## Code samples

### cf CLI

```cf
cf cloudforce-one requests constants get <project-type>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/constants \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Request constants retrieved successfully

#### Example

```json
{
  "properties": {
    "result": {
      "properties": {
        "priority": {
          "items": {
            "type": "string"
          },
          "type": "array"
        },
        "priority_token_surcharge": {
          "additionalProperties": {
            "type": "integer"
          },
          "type": "object"
        },
        "status": {
          "items": {
            "type": "string"
          },
          "type": "array"
        },
        "tlp": {
          "items": {
            "type": "string"
          },
          "type": "array"
        }
      },
      "type": "object"
    },
    "success": {
      "type": "boolean"
    }
  },
  "type": "object"
}
```

- `properties` (`get_RequestConstants.response.200.properties`; object, required)
  - `result` (`get_RequestConstants.response.200.properties.result`; object, required)
    - `properties` (`get_RequestConstants.response.200.properties.result.properties`; object, required)
      - `priority` (`get_RequestConstants.response.200.properties.result.properties.priority`; object, required)
        - `items` (`get_RequestConstants.response.200.properties.result.properties.priority.items`; object, required)
          - `type` (`get_RequestConstants.response.200.properties.result.properties.priority.items.type`; string, required)
            - example: `"string"`
        - `type` (`get_RequestConstants.response.200.properties.result.properties.priority.type`; string, required)
          - example: `"array"`
      - `priority_token_surcharge` (`get_RequestConstants.response.200.properties.result.properties.priority_token_surcharge`; object, required)
        - `additionalProperties` (`get_RequestConstants.response.200.properties.result.properties.priority_token_surcharge.additionalProperties`; object, required)
          - `type` (`get_RequestConstants.response.200.properties.result.properties.priority_token_surcharge.additionalProperties.type`; string, required)
            - example: `"integer"`
        - `type` (`get_RequestConstants.response.200.properties.result.properties.priority_token_surcharge.type`; string, required)
          - example: `"object"`
      - `status` (`get_RequestConstants.response.200.properties.result.properties.status`; object, required)
        - `items` (`get_RequestConstants.response.200.properties.result.properties.status.items`; object, required)
          - `type` (`get_RequestConstants.response.200.properties.result.properties.status.items.type`; string, required)
            - example: `"string"`
        - `type` (`get_RequestConstants.response.200.properties.result.properties.status.type`; string, required)
          - example: `"array"`
      - `tlp` (`get_RequestConstants.response.200.properties.result.properties.tlp`; object, required)
        - `items` (`get_RequestConstants.response.200.properties.result.properties.tlp.items`; object, required)
          - `type` (`get_RequestConstants.response.200.properties.result.properties.tlp.items.type`; string, required)
            - example: `"string"`
        - `type` (`get_RequestConstants.response.200.properties.result.properties.tlp.type`; string, required)
          - example: `"array"`
    - `type` (`get_RequestConstants.response.200.properties.result.type`; string, required)
      - example: `"object"`
  - `success` (`get_RequestConstants.response.200.properties.success`; object, required)
    - `type` (`get_RequestConstants.response.200.properties.success.type`; string, required)
      - example: `"boolean"`
- `type` (`get_RequestConstants.response.200.type`; string, required)
  - example: `"object"`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/constants/methods/get/index.md
