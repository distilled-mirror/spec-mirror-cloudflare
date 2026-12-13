---
title: "List RFIs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List RFIs

Path: API Reference › Cloudforce One › Requests

`GET /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}`

Retrieves a paginated list of RFIs with filtering and sorting options.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_RequestList.path.account_id`; string, required) — Account ID.
- `project_type` (`get_RequestList.path.project_type`; string, required) — RFI project type
  - one of `"threat-intelligence"`, `"incident-response"`, `"ir-emergency-response"`, `"table-top"`, `"pentest"`, `"irp"`, `"threat-hunting"`, `"cybersecurity-assessment"`, `"react-general"`, `"legal-response"`, `"soc-alerts"`, `"demo"` · example: `"threat-intelligence"`

## Query parameters

- `page` (`get_RequestList.query.page`; number, optional)
- `pageSize` (`get_RequestList.query.pageSize`; number, optional)
- `status` (`get_RequestList.query.status`; string, optional) — Status filter. Projects with a narrowed dashboard vocabulary accept only their customer-facing values.
- `search` (`get_RequestList.query.search`; string, optional)
- `createdBy` (`get_RequestList.query.createdBy`; string, optional) — Filter by creator email. NOTE: For the `legal-response` project type this query parameter is **rejected with HTTP 400** — the server derives the filter from the authenticated user's JWT automatically and does not accept a client-supplied value. Requests to `legal-response` with no valid JWT identity are rejected with HTTP 401.
- `assignee` (`get_RequestList.query.assignee`; string, optional)
- `requestType` (`get_RequestList.query.requestType`; string, optional)
- `priority` (`get_RequestList.query.priority`; string, optional)
- `tlp` (`get_RequestList.query.tlp`; string, optional)
- `id` (`get_RequestList.query.id`; string, optional)
- `readableId` (`get_RequestList.query.readableId`; string, optional)
- `summary` (`get_RequestList.query.summary`; string, optional)
- `accountId` (`get_RequestList.query.accountId`; string, optional)
- `metadata` (`get_RequestList.query.metadata`; string, optional) — JSON string object of metadata filters. Supports two formats: 1) Simple values for exact match (backward compatible): {"status": "open"} 2) Operator objects for advanced filtering: {"identifiers": {"operator": "contains_line", "value": "blah.com"}}. Available operators: 'eq' (exact match, default), 'contains' (substring match), 'contains_line' (match complete line in newline-separated text). Date fields are automatically normalized to YYYY-MM-DD format.
- `orderBy` (`get_RequestList.query.orderBy`; string, optional) — Sort field. SOC Communications support customer-safe latest_activity ordering.
- `order` (`get_RequestList.query.order`; string, optional)

## Code samples

### cf CLI

```cf
cf cloudforce-one requests list \
    --project-type <project-type>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns a paginated list of RFIs.

#### Example

```json
{
  "pagination": {
    "page": 0,
    "pageSize": 0,
    "total": 0,
    "totalPages": 0
  },
  "result": [
    {
      "accountId": "string",
      "createdAt": "string",
      "createdBy": "string",
      "description": "string",
      "id": "string",
      "priority_id": 0,
      "projectType": "string",
      "status": "string",
      "title": "string",
      "updatedAt": "string"
    }
  ],
  "success": "true"
}
```

- `pagination` (`get_RequestList.response.200.pagination`; object, required)
  - `page` (`get_RequestList.response.200.pagination.page`; number, required) — Current page
  - `pageSize` (`get_RequestList.response.200.pagination.pageSize`; number, required) — Items per page
  - `total` (`get_RequestList.response.200.pagination.total`; number, required) — Total items
  - `totalPages` (`get_RequestList.response.200.pagination.totalPages`; number, required) — Total pages
- `result` (`get_RequestList.response.200.result`; array of object, required)
  - `accountId` (`get_RequestList.response.200.result.accountId`; string, required) — Account ID
  - `createdAt` (`get_RequestList.response.200.result.createdAt`; string, required) — ISO timestamp
  - `createdBy` (`get_RequestList.response.200.result.createdBy`; string, required) — Creator email
  - `description` (`get_RequestList.response.200.result.description`; string, required) — RFI description
  - `id` (`get_RequestList.response.200.result.id`; string, required) — RFI UUID
  - `projectType` (`get_RequestList.response.200.result.projectType`; string, required) — Project type
  - `status` (`get_RequestList.response.200.result.status`; string, required) — RFI status
  - `title` (`get_RequestList.response.200.result.title`; string, required) — RFI title
  - `updatedAt` (`get_RequestList.response.200.result.updatedAt`; string, required) — ISO timestamp
  - `priority_id` (`get_RequestList.response.200.result.priority_id`; integer, optional, nullable) — Raw stored Threat Intelligence priority. Values 64, 128, and 192 are authoritative; clients display null, 32, 255, and unsupported values as Unknown.
- `success` (`get_RequestList.response.200.success`; string, required)
  - example: `"true"`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/methods/list/index.md
