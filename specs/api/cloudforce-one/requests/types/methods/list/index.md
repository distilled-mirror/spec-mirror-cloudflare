---
title: "List visible request types for a project (dashboard)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List visible request types for a project (dashboard)

Path: API Reference › Cloudforce One › Requests › Types

`GET /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/types`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/types`

Returns request types available to dashboard (external) callers. For restricted project types (e.g. legal-response), only the allowlisted subset is returned.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_DashboardRequestTypesList.path.account_id`; string, required)
- `project_type` (`get_DashboardRequestTypesList.path.project_type`; string, required)

## Code samples

### cf CLI

```cf
cf cloudforce-one requests types list \
    --project-type <project-type>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/types \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Request types listed successfully

#### Example

```json
{
  "result": {
    "project_type": "string",
    "request_types": [
      {
        "category": "string",
        "description": "string",
        "id": "string",
        "message_tokens": 0,
        "name": "string",
        "request_tokens": 0,
        "response_tokens": 0,
        "result": "string",
        "source": "string"
      }
    ],
    "total": 0
  },
  "success": true
}
```

- `result` (`get_DashboardRequestTypesList.response.200.result`; object, required)
  - `project_type` (`get_DashboardRequestTypesList.response.200.result.project_type`; string, required)
  - `request_types` (`get_DashboardRequestTypesList.response.200.result.request_types`; array of object, required)
    - `category` (`get_DashboardRequestTypesList.response.200.result.request_types.category`; string, required, nullable)
    - `description` (`get_DashboardRequestTypesList.response.200.result.request_types.description`; string, required)
    - `id` (`get_DashboardRequestTypesList.response.200.result.request_types.id`; string, required)
    - `message_tokens` (`get_DashboardRequestTypesList.response.200.result.request_types.message_tokens`; integer, required)
      - minimum: `0`
    - `name` (`get_DashboardRequestTypesList.response.200.result.request_types.name`; string, required)
    - `request_tokens` (`get_DashboardRequestTypesList.response.200.result.request_types.request_tokens`; integer, required)
      - minimum: `0`
    - `response_tokens` (`get_DashboardRequestTypesList.response.200.result.request_types.response_tokens`; integer, required)
      - minimum: `0`
    - `result` (`get_DashboardRequestTypesList.response.200.result.request_types.result`; string, required, nullable)
    - `source` (`get_DashboardRequestTypesList.response.200.result.request_types.source`; string, required)
  - `total` (`get_DashboardRequestTypesList.response.200.result.total`; number, required)
- `success` (`get_DashboardRequestTypesList.response.200.success`; boolean, required)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/types/methods/list/index.md
