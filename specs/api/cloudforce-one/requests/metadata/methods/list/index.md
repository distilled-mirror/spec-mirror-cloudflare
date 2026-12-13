---
title: "List metadata fields for an RFI type"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List metadata fields for an RFI type

Path: API Reference › Cloudforce One › Requests › Metadata

`GET /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/metadata`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/metadata`

Get custom metadata fields available for the specified project type

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_DashboardMetadataFieldList.path.account_id`; string, required) — Account ID
- `project_type` (`get_DashboardMetadataFieldList.path.project_type`; string, required) — Project type
  - one of `"threat-intelligence"`, `"incident-response"`, `"ir-emergency-response"`, `"table-top"`, `"pentest"`, `"irp"`, `"threat-hunting"`, `"cybersecurity-assessment"`, `"react-general"`, `"legal-response"`, `"soc-alerts"`, `"demo"`

## Query parameters

- `request_type` (`get_DashboardMetadataFieldList.query.request_type`; string, optional) — Filter fields to those applicable to this request type. Fields without request type restrictions are always included.
- `country` (`get_DashboardMetadataFieldList.query.country`; string, optional) — Exclude fields restricted for this alpha-2 country code
  - maxLength: `2` · minLength: `2` · pattern: `^[A-Z]{2}$`

## Code samples

### cf CLI

```cf
cf cloudforce-one requests metadata list \
    --project-type <project-type>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/metadata \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Metadata fields retrieved successfully

#### Example

```json
{
  "data": [
    {
      "created": "string",
      "defaultValue": "string",
      "description": "string",
      "displayOrder": 0,
      "fieldLabel": "string",
      "fieldName": "string",
      "fieldType": "string",
      "id": "string",
      "options": [
        "string"
      ],
      "projectType": "string",
      "public": true,
      "required": true,
      "sectionID": "string",
      "sectionLabel": "string",
      "updated": "string",
      "validation": {
        "max": 0,
        "maxLength": 0,
        "min": 0,
        "minLength": 0,
        "pattern": "string",
        "requiredWhen": {
          "property1": "string",
          "property2": "string"
        },
        "visibility": {
          "exclude_countries": [
            "st"
          ],
          "include_request_types": [
            "string"
          ]
        },
        "visibleWhen": {
          "property1": "string",
          "property2": "string"
        }
      }
    }
  ],
  "success": true
}
```

- `data` (`get_DashboardMetadataFieldList.response.200.data`; array of object, required)
  - `created` (`get_DashboardMetadataFieldList.response.200.data.created`; string, required)
  - `displayOrder` (`get_DashboardMetadataFieldList.response.200.data.displayOrder`; number, required)
  - `fieldLabel` (`get_DashboardMetadataFieldList.response.200.data.fieldLabel`; string, required)
  - `fieldName` (`get_DashboardMetadataFieldList.response.200.data.fieldName`; string, required)
  - `fieldType` (`get_DashboardMetadataFieldList.response.200.data.fieldType`; string, required)
  - `id` (`get_DashboardMetadataFieldList.response.200.data.id`; string, required)
  - `projectType` (`get_DashboardMetadataFieldList.response.200.data.projectType`; string, required)
  - `public` (`get_DashboardMetadataFieldList.response.200.data.public`; boolean, required)
  - `required` (`get_DashboardMetadataFieldList.response.200.data.required`; boolean, required)
  - `updated` (`get_DashboardMetadataFieldList.response.200.data.updated`; string, required)
  - `defaultValue` (`get_DashboardMetadataFieldList.response.200.data.defaultValue`; any of, optional)
    - any of the following: `string`, `number`, `boolean`
  - `description` (`get_DashboardMetadataFieldList.response.200.data.description`; string, optional)
  - `options` (`get_DashboardMetadataFieldList.response.200.data.options`; array of string, optional)
  - `sectionID` (`get_DashboardMetadataFieldList.response.200.data.sectionID`; string, optional)
  - `sectionLabel` (`get_DashboardMetadataFieldList.response.200.data.sectionLabel`; string, optional)
  - `validation` (`get_DashboardMetadataFieldList.response.200.data.validation`; object, optional)
    - `max` (`get_DashboardMetadataFieldList.response.200.data.validation.max`; number, optional)
    - `maxLength` (`get_DashboardMetadataFieldList.response.200.data.validation.maxLength`; number, optional)
    - `min` (`get_DashboardMetadataFieldList.response.200.data.validation.min`; number, optional)
    - `minLength` (`get_DashboardMetadataFieldList.response.200.data.validation.minLength`; number, optional)
    - `pattern` (`get_DashboardMetadataFieldList.response.200.data.validation.pattern`; string, optional)
    - `requiredWhen` (`get_DashboardMetadataFieldList.response.200.data.validation.requiredWhen`; map of any of, optional) — Require this field only when the predicate matches sibling values.
    - `visibility` (`get_DashboardMetadataFieldList.response.200.data.validation.visibility`; object, optional) — Controls which request types and countries this field is shown for.
      - `exclude_countries` (`get_DashboardMetadataFieldList.response.200.data.validation.visibility.exclude_countries`; array of string, optional) — Hide this field for these alpha-2 country codes. If absent or empty, applies to all countries.
        - maxLength: `2` · minLength: `2` · pattern: `^[A-Z]{2}$`
      - `include_request_types` (`get_DashboardMetadataFieldList.response.200.data.validation.visibility.include_request_types`; array of string, optional) — Show this field only for these request types. If absent or empty, applies to all request types.
    - `visibleWhen` (`get_DashboardMetadataFieldList.response.200.data.validation.visibleWhen`; map of any of, optional) — Show this field only when the predicate matches sibling values.
- `success` (`get_DashboardMetadataFieldList.response.200.success`; boolean, required)

### 401

Unauthorized


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/metadata/methods/list/index.md
