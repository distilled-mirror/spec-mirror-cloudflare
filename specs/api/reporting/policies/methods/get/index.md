---
title: "Get a reporting policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a reporting policy

Path: API Reference › Reporting › Policies

`GET /accounts/{account_id}/reporting/policies/{policy_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/reporting/policies/{policy_id}`

Gets a reporting policy by identifier.

Accepted token permissions (at least one required): `#reports:read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `policy_id` (`reporting-policies-get.path.policy_id`; string, required) — Unique identifier for the policy (UUID format)
  - format: `uuid` · example: `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`
- `account_id` (`reporting-policies-get.path.account_id`; string, required) — Cloudflare public account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[a-f0-9]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf reporting policies get <policy-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/reporting/policies/$POLICY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Policy retrieved successfully

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "enabled": true,
    "policy_description": "Generates a comprehensive security report every Monday covering firewall events and threat analysis",
    "policy_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "policy_name": "Weekly Security Report",
    "policy_schedule": "0 9 * * 1",
    "valid_from": "2024-01-01T00:00:00Z",
    "valid_to": "2024-12-31T23:59:59Z",
    "version": 1
  },
  "success": true
}
```

- `result` (`reporting-policies-get.response.200.result`; object, required, nullable)
  - `enabled` (`reporting-policies-get.response.200.result.enabled`; boolean, required) — Whether the policy is currently active and will generate reports according to schedule
    - example: `true`
  - `policy_id` (`reporting-policies-get.response.200.result.policy_id`; string, required) — Unique identifier for the policy (UUID format)
    - format: `uuid` · example: `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`
  - `policy_name` (`reporting-policies-get.response.200.result.policy_name`; string, required) — Human-readable name for the policy (required, non-empty)
    - minLength: `1` · example: `"Weekly Security Report"`
  - `policy_schedule` (`reporting-policies-get.response.200.result.policy_schedule`; string, required) — Cron expression for scheduling (format: minute hour day month weekday). Example: '0 9 * * 1' runs every Monday at 9:00 AM
    - pattern: `^(\*|([0-9]|1[0-9]|2[0-9]|3[0-9]|4[0-9]|5[0-9])|\*\/[0-9]+)\s+(\*|([0-9]|1[0-9]|2[0-3])|\*\/[0-9]+)\s+(\*|([1-9]|1[0-9]|2[0-9]|3[0-1])|\*\/[0-9]+)\s+(\*|([1-9]|1[0-2])|\*\/[0-9]+)\s+(\*|[0-6]|\*\/[0-9]+)$` · example: `"0 9 * * 1"`
  - `valid_from` (`reporting-policies-get.response.200.result.valid_from`; string, required, nullable) — Start date when this policy version becomes effective
    - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
  - `version` (`reporting-policies-get.response.200.result.version`; integer, required) — Version number of the policy (incremented when policy is modified, starts at 1)
    - minimum: `0` · example: `1`
  - `policy_description` (`reporting-policies-get.response.200.result.policy_description`; string, optional) — Optional detailed description of what the policy does and when it runs
    - default: `""` · example: `"Generates a comprehensive security report every Monday covering firewall events and threat analysis"`
  - `valid_to` (`reporting-policies-get.response.200.result.valid_to`; string, optional, nullable) — End date when this policy version expires (omitted for active policies)
    - format: `date-time` · example: `"2024-12-31T23:59:59Z"`
- `success` (`reporting-policies-get.response.200.success`; boolean, required)
  - one of `true`
- `errors` (`reporting-policies-get.response.200.errors`; array of object, optional)
  - default: `[]`
  - `code` (`reporting-policies-get.response.200.errors.code`; number, required)
    - example: `10000`
  - `message` (`reporting-policies-get.response.200.errors.message`; string, required)
    - example: `"Authentication error"`
- `messages` (`reporting-policies-get.response.200.messages`; array of object, optional)
  - default: `[]`
  - `code` (`reporting-policies-get.response.200.messages.code`; number, required)
    - example: `10000`
  - `message` (`reporting-policies-get.response.200.messages.message`; string, required)
    - example: `"This is an example message"`

### 404

Policy not found

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "Authentication error"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`reporting-policies-get.response.404.errors`; array of object, required)
  - `code` (`reporting-policies-get.response.404.errors.code`; number, required)
    - example: `10000`
  - `message` (`reporting-policies-get.response.404.errors.message`; string, required)
    - example: `"Authentication error"`
- `result` (`reporting-policies-get.response.404.result`; object, required, nullable)
- `success` (`reporting-policies-get.response.404.success`; boolean, required)
  - one of `false`
- `messages` (`reporting-policies-get.response.404.messages`; array of object, optional)
  - default: `[]`
  - `code` (`reporting-policies-get.response.404.messages.code`; number, required)
    - example: `10000`
  - `message` (`reporting-policies-get.response.404.messages.message`; string, required)
    - example: `"This is an example message"`


Source: https://docs.cf-api-docs.workers.dev/api/reporting/policies/methods/get/index.md
