---
title: "Creates a new RFI"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Creates a new RFI

Path: API Reference › Cloudforce One › Requests

`POST /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}`

Creates a new Request for Information with the specified project type and details.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_RequestCreate.path.account_id`; string, required) — Account ID.
- `project_type` (`post_RequestCreate.path.project_type`; string, required) — RFI project type
  - one of `"threat-intelligence"`, `"incident-response"`, `"ir-emergency-response"`, `"table-top"`, `"pentest"`, `"irp"`, `"threat-hunting"`, `"cybersecurity-assessment"`, `"react-general"`, `"legal-response"`, `"soc-alerts"`, `"demo"` · example: `"threat-intelligence"`

## Request body

- `description` (`post_RequestCreate.description`; string, optional) — RFI description (optional). Defaults to an empty string when omitted.
  - example: `"We need analysis of domain patterns observed in recent security events"`
- `eventId` (`post_RequestCreate.eventId`; string, optional, nullable) — Optional related event ID
  - example: `"event-456"`
- `metadata` (`post_RequestCreate.metadata`; object, optional) — Optional metadata fields specific to the RFI type
- `priority` (`post_RequestCreate.priority`; string, optional) — RFI priority. Four-level projects use `low`, `routine`, `high`, `urgent`; existing projects retain legacy `low`->routine compatibility. `medium`, `critical`, and `unknown` remain accepted legacy aliases. Defaults to `routine`.
  - one of `"low"`, `"routine"`, `"high"`, `"urgent"`, `"unknown"`, `"medium"`, `"critical"` · example: `"routine"`
- `request_type` (`post_RequestCreate.request_type`; string, optional, nullable) — Optional request type for the request
- `subtypeId` (`post_RequestCreate.subtypeId`; string, optional, nullable) — Optional subtype ID
  - example: `"subtype-123"`
- `title` (`post_RequestCreate.title`; string, optional) — RFI title (optional). When omitted, the server generates a summary from the request type and readable ID.
  - example: `"Investigation into suspicious domain activity"`
- `tlp` (`post_RequestCreate.tlp`; string, optional) — Traffic Light Protocol level. Canonical values are `clear`, `green`, `amber`, `amber-strict`, `red`, `purple`. `white` and `amber+strict` are accepted input aliases; responses always use the canonical spelling.
  - one of `"clear"`, `"green"`, `"amber"`, `"amber-strict"`, `"red"`, `"purple"`, `"white"`, `"amber+strict"` · example: `"amber"`

## Example request

```json
{
  "description": "We need analysis of domain patterns observed in recent security events",
  "eventId": "event-456",
  "metadata": {},
  "priority": "routine",
  "request_type": "string",
  "subtypeId": "subtype-123",
  "title": "Investigation into suspicious domain activity",
  "tlp": "amber"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one requests create <project-type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"description":"We need analysis of domain patterns observed in recent security events","eventId":"event-456","priority":"routine","subtypeId":"subtype-123","title":"Investigation into suspicious domain activity","tlp":"amber"}'
```

## Responses

### 201

Returns the created RFI.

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

- `account` (`post_RequestCreate.response.201.account`; object, required)
  - `anniversary` (`post_RequestCreate.response.201.account.anniversary`; string, required) — Account anniversary
    - format: `date-time` · example: `"2024-12-30T17:31:04.914016Z"`
  - `id` (`post_RequestCreate.response.201.account.id`; string, required) — Account UUID
    - example: `"ab6b12f7ff92ba7a4d00c306ea7361aa"`
  - `name` (`post_RequestCreate.response.201.account.name`; string, required) — Account name
    - example: `"JPMC"`
- `assignee` (`post_RequestCreate.response.201.assignee`; string, required, nullable) — Assignee email
  - example: `"juliette@cloudflare.com"`
- `completed` (`post_RequestCreate.response.201.completed`; string, required, nullable) — Completion timestamp
  - format: `date-time`
- `created` (`post_RequestCreate.response.201.created`; string, required) — Creation timestamp
  - format: `date-time` · example: `"2025-09-03T00:35:11.194629Z"`
- `id` (`post_RequestCreate.response.201.id`; string, required) — RFI UUID
  - example: `"4c27f9a8-6050-41a7-bc8a-b417641e646d"`
- `investigation_id` (`post_RequestCreate.response.201.investigation_id`; string, required, nullable) — Linked Casefiles case UUID. Null until an analyst links a case to the request.
  - example: `"75a73d09-5938-4544-aeba-ab791dcdb445"`
- `is_free_request` (`post_RequestCreate.response.201.is_free_request`; boolean, required) — Whether this is a free request
- `message_tokens` (`post_RequestCreate.response.201.message_tokens`; number, required) — Total message tokens
- `priority` (`post_RequestCreate.response.201.priority`; string, required) — Request priority
  - one of `"unknown"`, `"low"`, `"routine"`, `"medium"`, `"high"`, `"urgent"`, `"critical"` · example: `"high"`
- `readable_id` (`post_RequestCreate.response.201.readable_id`; string, required) — Human-readable ID
  - example: `"RFI-2025-000014"`
- `release_entitlements` (`post_RequestCreate.response.201.release_entitlements`; string, required, nullable) — Release entitlements
- `report_id` (`post_RequestCreate.response.201.report_id`; string, required) — Report UUID
  - example: `"00000000-0000-0000-0000-000000000000"`
- `request` (`post_RequestCreate.response.201.request`; object, required)
  - `category` (`post_RequestCreate.response.201.request.category`; string, required) — Request category
    - example: `"Threat Research"`
  - `message_tokens` (`post_RequestCreate.response.201.request.message_tokens`; number, required) — Message tokens used
    - example: `2`
  - `name` (`post_RequestCreate.response.201.request.name`; string, required) — Request type name
    - example: `"Traffic Analysis - IOCs"`
  - `request_tokens` (`post_RequestCreate.response.201.request.request_tokens`; number, required) — Request tokens used
    - example: `6`
  - `response_tokens` (`post_RequestCreate.response.201.request.response_tokens`; number, required) — Response tokens used
    - example: `3`
  - `result` (`post_RequestCreate.response.201.request.result`; string, required) — Expected result type
    - example: `"Indicators of Compromise"`
  - `source` (`post_RequestCreate.response.201.request.source`; string, required) — Request source
- `status` (`post_RequestCreate.response.201.status`; string, required) — RFI status. Project-specific dashboard surfaces may return a narrowed customer-facing vocabulary.
  - one of `"draft"`, `"submitted"`, `"accepted"`, `"in_progress"`, `"awaiting_customer"`, `"awaiting_external"`, `"response_needed"`, `"completed"`, `"closed"` · example: `"accepted"`
- `summary` (`post_RequestCreate.response.201.summary`; string, required) — RFI summary
  - example: `"RFI on jpmorgan-access[.]com"`
- `tlp` (`post_RequestCreate.response.201.tlp`; string, required) — TLP classification
  - one of `"clear"`, `"green"`, `"amber"`, `"red"` · example: `"red"`
- `tokens` (`post_RequestCreate.response.201.tokens`; number, required) — Total tokens used
  - example: `9`
- `updated` (`post_RequestCreate.response.201.updated`; string, required) — Last update timestamp
  - format: `date-time` · example: `"2025-09-03T19:45:47.412319Z"`
- `priority_id` (`post_RequestCreate.response.201.priority_id`; integer, optional, nullable) — Raw stored Threat Intelligence priority. Values 64, 128, and 192 are authoritative; clients display null, 32, 255, and unsupported values as Unknown.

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

- `errors` (`post_RequestCreate.response.400.errors`; array of object, required)
  - `message` (`post_RequestCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_RequestCreate.response.400.result`; object, required)
- `success` (`post_RequestCreate.response.400.success`; boolean, required)

### 500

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

- `errors` (`post_RequestCreate.response.500.errors`; array of object, required)
  - `message` (`post_RequestCreate.response.500.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_RequestCreate.response.500.result`; object, required)
- `success` (`post_RequestCreate.response.500.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/methods/create/index.md
