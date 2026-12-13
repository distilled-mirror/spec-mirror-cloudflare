---
title: "Get request token quota"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get request token quota

Path: API Reference › Cloudforce One › Requests › Quota

`GET /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/quota`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/quota`

Returns the account's token quota for the current anniversary quarter: total granted, used, remaining, and the quarter/anniversary boundaries. Also returns the annual allocation, usage, and remaining tokens for the current anniversary year; quarterly remaining controls usage.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_RequestQuota.path.account_id`; string, required) — Account ID.
- `project_type` (`get_RequestQuota.path.project_type`; string, required) — RFI project type
  - one of `"threat-intelligence"`, `"incident-response"`, `"ir-emergency-response"`, `"table-top"`, `"pentest"`, `"irp"`, `"threat-hunting"`, `"cybersecurity-assessment"`, `"react-general"`, `"legal-response"`, `"soc-alerts"`, `"demo"` · example: `"threat-intelligence"`

## Code samples

### cf CLI

```cf
cf cloudforce-one requests quota get <project-type>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/quota \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Quota information

#### Example

```json
{
  "result": {
    "anniversary_date": "2019-08-24T14:15:22Z",
    "annual_allocation": 0,
    "annual_remaining": 0,
    "annual_used": 0,
    "quarter_end": "2019-08-24T14:15:22Z",
    "quarter_start": "2019-08-24T14:15:22Z",
    "quota": 0,
    "remaining": 0,
    "used": 0
  },
  "success": true
}
```

- `result` (`get_RequestQuota.response.200.result`; object, required)
  - `anniversary_date` (`get_RequestQuota.response.200.result.anniversary_date`; string, required)
    - format: `date-time`
  - `annual_allocation` (`get_RequestQuota.response.200.result.annual_allocation`; integer, required)
    - minimum: `0`
  - `annual_remaining` (`get_RequestQuota.response.200.result.annual_remaining`; integer, required) — Informational annual allocation remaining; quarterly remaining controls usage
    - minimum: `0`
  - `annual_used` (`get_RequestQuota.response.200.result.annual_used`; integer, required) — Tokens used during the current account anniversary year
    - minimum: `0`
  - `quarter_end` (`get_RequestQuota.response.200.result.quarter_end`; string, required)
    - format: `date-time`
  - `quarter_start` (`get_RequestQuota.response.200.result.quarter_start`; string, required)
    - format: `date-time`
  - `quota` (`get_RequestQuota.response.200.result.quota`; integer, required) — Quarterly token allocation
    - minimum: `0`
  - `remaining` (`get_RequestQuota.response.200.result.remaining`; integer, required)
    - minimum: `0`
  - `used` (`get_RequestQuota.response.200.result.used`; integer, required)
    - minimum: `0`
- `success` (`get_RequestQuota.response.200.success`; boolean, required)

### 404

Project type does not use token billing, or account not found

### 422

Account has an invalid anniversary date


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/quota/methods/get/index.md
