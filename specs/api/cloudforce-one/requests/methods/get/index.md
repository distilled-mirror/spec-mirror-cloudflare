---
title: "Get an RFI by ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an RFI by ID

Path: API Reference › Cloudforce One › Requests

`GET /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/{request_id}`

Retrieves a specific RFI by its UUID with related data.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_RequestRead.path.account_id`; string, required) — Account ID.
- `project_type` (`get_RequestRead.path.project_type`; string, required) — RFI project type. Valid values: threat-intelligence, incident-response, ir-emergency-response, table-top, pentest, irp, threat-hunting, cybersecurity-assessment, react-general, legal-response, soc-alerts, demo
  - one of `"threat-intelligence"`, `"incident-response"`, `"ir-emergency-response"`, `"table-top"`, `"pentest"`, `"irp"`, `"threat-hunting"`, `"cybersecurity-assessment"`, `"react-general"`, `"legal-response"`, `"soc-alerts"`, `"demo"` · example: `"threat-intelligence"`
- `request_id` (`get_RequestRead.path.request_id`; string, required) — RFI UUID

## Code samples

### cf CLI

```cf
cf cloudforce-one requests get <request-id> \
    --project-type <project-type>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/$REQUEST_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the RFI details with related data.

#### Example

```json
{
  "account": {
    "anniversary": "2024-12-30T17:31:04.914016Z",
    "id": "ab6b12f7ff92ba7a4d00c306ea7361aa",
    "name": "JPMC"
  },
  "assignee": "juliette@cloudflare.com",
  "completed": "2019-08-24T14:15:22Z",
  "created": "2025-09-03T00:35:11.194629Z",
  "id": "4c27f9a8-6050-41a7-bc8a-b417641e646d",
  "investigation_id": "75a73d09-5938-4544-aeba-ab791dcdb445",
  "is_free_request": true,
  "message_tokens": 0,
  "priority": "high",
  "priority_id": 0,
  "readable_id": "RFI-2025-000014",
  "release_entitlements": "string",
  "report_id": "00000000-0000-0000-0000-000000000000",
  "request": {
    "category": "Threat Research",
    "message_tokens": 2,
    "name": "Traffic Analysis - IOCs",
    "request_tokens": 6,
    "response_tokens": 3,
    "result": "Indicators of Compromise",
    "source": "string"
  },
  "status": "accepted",
  "summary": "RFI on jpmorgan-access[.]com",
  "tlp": "red",
  "tokens": 9,
  "updated": "2025-09-03T19:45:47.412319Z"
}
```

- `account` (`get_RequestRead.response.200.account`; object, required)
  - `anniversary` (`get_RequestRead.response.200.account.anniversary`; string, required) — Account anniversary
    - format: `date-time` · example: `"2024-12-30T17:31:04.914016Z"`
  - `id` (`get_RequestRead.response.200.account.id`; string, required) — Account UUID
    - example: `"ab6b12f7ff92ba7a4d00c306ea7361aa"`
  - `name` (`get_RequestRead.response.200.account.name`; string, required) — Account name
    - example: `"JPMC"`
- `assignee` (`get_RequestRead.response.200.assignee`; string, required, nullable) — Assignee email
  - example: `"juliette@cloudflare.com"`
- `completed` (`get_RequestRead.response.200.completed`; string, required, nullable) — Completion timestamp
  - format: `date-time`
- `created` (`get_RequestRead.response.200.created`; string, required) — Creation timestamp
  - format: `date-time` · example: `"2025-09-03T00:35:11.194629Z"`
- `id` (`get_RequestRead.response.200.id`; string, required) — RFI UUID
  - example: `"4c27f9a8-6050-41a7-bc8a-b417641e646d"`
- `investigation_id` (`get_RequestRead.response.200.investigation_id`; string, required, nullable) — Linked Casefiles case UUID. Null until an analyst links a case to the request.
  - example: `"75a73d09-5938-4544-aeba-ab791dcdb445"`
- `is_free_request` (`get_RequestRead.response.200.is_free_request`; boolean, required) — Whether this is a free request
- `message_tokens` (`get_RequestRead.response.200.message_tokens`; number, required) — Total message tokens
- `priority` (`get_RequestRead.response.200.priority`; string, required) — Request priority
  - one of `"unknown"`, `"low"`, `"routine"`, `"medium"`, `"high"`, `"urgent"`, `"critical"` · example: `"high"`
- `readable_id` (`get_RequestRead.response.200.readable_id`; string, required) — Human-readable ID
  - example: `"RFI-2025-000014"`
- `release_entitlements` (`get_RequestRead.response.200.release_entitlements`; string, required, nullable) — Release entitlements
- `report_id` (`get_RequestRead.response.200.report_id`; string, required) — Report UUID
  - example: `"00000000-0000-0000-0000-000000000000"`
- `request` (`get_RequestRead.response.200.request`; object, required)
  - `category` (`get_RequestRead.response.200.request.category`; string, required) — Request category
    - example: `"Threat Research"`
  - `message_tokens` (`get_RequestRead.response.200.request.message_tokens`; number, required) — Message tokens used
    - example: `2`
  - `name` (`get_RequestRead.response.200.request.name`; string, required) — Request type name
    - example: `"Traffic Analysis - IOCs"`
  - `request_tokens` (`get_RequestRead.response.200.request.request_tokens`; number, required) — Request tokens used
    - example: `6`
  - `response_tokens` (`get_RequestRead.response.200.request.response_tokens`; number, required) — Response tokens used
    - example: `3`
  - `result` (`get_RequestRead.response.200.request.result`; string, required) — Expected result type
    - example: `"Indicators of Compromise"`
  - `source` (`get_RequestRead.response.200.request.source`; string, required) — Request source
- `status` (`get_RequestRead.response.200.status`; string, required) — RFI status. Project-specific dashboard surfaces may return a narrowed customer-facing vocabulary.
  - one of `"draft"`, `"submitted"`, `"accepted"`, `"in_progress"`, `"awaiting_customer"`, `"awaiting_external"`, `"response_needed"`, `"completed"`, `"closed"` · example: `"accepted"`
- `summary` (`get_RequestRead.response.200.summary`; string, required) — RFI summary
  - example: `"RFI on jpmorgan-access[.]com"`
- `tlp` (`get_RequestRead.response.200.tlp`; string, required) — TLP classification
  - one of `"clear"`, `"green"`, `"amber"`, `"red"` · example: `"red"`
- `tokens` (`get_RequestRead.response.200.tokens`; number, required) — Total tokens used
  - example: `9`
- `updated` (`get_RequestRead.response.200.updated`; string, required) — Last update timestamp
  - format: `date-time` · example: `"2025-09-03T19:45:47.412319Z"`
- `priority_id` (`get_RequestRead.response.200.priority_id`; integer, optional, nullable) — Raw stored Threat Intelligence priority. Values 64, 128, and 192 are authoritative; clients display null, 32, 255, and unsupported values as Unknown.

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`get_RequestRead.response.400.errors`; array of object, required)
  - `message` (`get_RequestRead.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_RequestRead.response.400.result`; object, required)
- `success` (`get_RequestRead.response.400.success`; boolean, required)

### 404

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`get_RequestRead.response.404.errors`; array of object, required)
  - `message` (`get_RequestRead.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_RequestRead.response.404.result`; object, required)
- `success` (`get_RequestRead.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/methods/get/index.md
