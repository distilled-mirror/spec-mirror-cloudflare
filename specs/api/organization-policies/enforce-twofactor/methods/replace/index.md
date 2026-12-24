---
title: "Enable or disable the enforce-twofactor policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Enable or disable the enforce-twofactor policy

Path: API Reference › Organization Policies › Enforce Twofactor

`PUT /organizations/{organization_id}/policies/enforce-twofactor`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/policies/enforce-twofactor`

Accept desired intent, not proof that any Account requires two-factor authentication yet. Only a root organization can enable this policy; a Sub-Org enable returns 409 (2015). Only a validated enabled:true request consults the selected-Org enable Gate. Disable releases this policy's locks without changing any Account's current 2FA value. The JSON request body is limited to 65,536 bytes (64 KiB) on the wire, including whitespace and escape sequences; exceeding that limit returns HTTP 413 independently of the 1,000 initial-exclusion limit.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `organization_id` (`organization-policies-enforce-twofactor-update.path.organization_id`; string, required) — Lowercase hexadecimal tag of the selected root or Sub-Org.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`

## Header parameters

- `If-Policy-Revision` (`organization-policies-enforce-twofactor-update.header.If-Policy-Revision`; integer, required) — Expected local policy edit revision; 0 means no local policy.
  - format: `int64` · minimum: `0`

## Request body

_Required._

JSON body of at most 65,536 bytes, including whitespace and escapes.

One of the following:

- `organization-policies_EnableEnforceTwoFactorRequest`
  - `enabled` (`organization-policies_EnableEnforceTwoFactorRequest.enabled`; boolean, required) — Must be true to request enforce-twofactor On intent at a root organization.
    - one of `true`
  - `initial_excluded_account_ids` (`organization-policies_EnableEnforceTwoFactorRequest.initial_excluded_account_ids`; array of string, optional) — Whole-Account exclusions committed atomically on first enable.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
- `organization-policies_DisablePolicyRequest`
  - `enabled` (`organization-policies_DisablePolicyRequest.enabled`; boolean, required) — Must be false to request lock-only policy disablement.
    - one of `false`

## Example request

```json
{
  "enabled": true,
  "initial_excluded_account_ids": [
    "stringstringstringstringstringst"
  ]
}
```

## Code samples

### cf CLI

```cf
cf organization-policies enforce-twofactor replace <organization-id> \
    --if-policy-revision <if-policy-revision> \
    --enabled
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/policies/enforce-twofactor \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H "If-Policy-Revision: $IF_POLICY_REVISION" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true}'
```

## Responses

### 202

Durable policy intent was accepted.

#### Example

```json
{
  "errors": [],
  "result": {
    "enabled": true,
    "id": "default-deny",
    "progress_status": "pending",
    "revision": 0,
    "state": "enabled"
  },
  "success": true
}
```

- `errors` (`organization-policies-enforce-twofactor-update.response.202.errors`; array of object, required) — Empty on success.
  - `code` (`organization-policies-enforce-twofactor-update.response.202.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-update.response.202.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-update.response.202.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-update.response.202.result`; object, required) — Accepted desired state, revision and intent acknowledgement.
  - `enabled` (`organization-policies-enforce-twofactor-update.response.202.result.enabled`; boolean, required) — Requested local desired On or Off intent.
  - `id` (`organization-policies-enforce-twofactor-update.response.202.result.id`; string, required) — Stable key of the accepted policy intent.
    - one of `"default-deny"`, `"enforce-twofactor"`
  - `progress_status` (`organization-policies-enforce-twofactor-update.response.202.result.progress_status`; string, required) — Intent acknowledgement, not a current progress snapshot. An accepted On reassertion can report pending even if GET detail shows up_to_date.
    - one of `"pending"`, `"unknown"`, `"applying"`, `"removing"`, `"up_to_date"`, `"off"`
  - `revision` (`organization-policies-enforce-twofactor-update.response.202.result.revision`; integer, required) — Edit revision after accepting the write.
    - format: `int64`
  - `state` (`organization-policies-enforce-twofactor-update.response.202.result.state`; string, required) — Locally retained policy lifecycle state after the write.
    - one of `"enabled"`, `"disabling"`, `"disabled"`
- `success` (`organization-policies-enforce-twofactor-update.response.202.success`; boolean, required) — True when the intent write was accepted.
  - one of `true`

### 400

Invalid selected organization, query, cursor or write payload (444, 2009, 2011).

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "http://example.com",
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`organization-policies-enforce-twofactor-update.response.400.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-update.response.400.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-update.response.400.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-update.response.400.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-update.response.400.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-update.response.400.success`; boolean, required) — False when the request failed.
  - one of `false`

### 401

JWT verification failed (2004).

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "http://example.com",
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`organization-policies-enforce-twofactor-update.response.401.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-update.response.401.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-update.response.401.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-update.response.401.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-update.response.401.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-update.response.401.success`; boolean, required) — False when the request failed.
  - one of `false`

### 403

Missing selected-Org permission (2005) or enable Gate denied (2013).

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "http://example.com",
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`organization-policies-enforce-twofactor-update.response.403.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-update.response.403.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-update.response.403.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-update.response.403.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-update.response.403.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-update.response.403.success`; boolean, required) — False when the request failed.
  - one of `false`

### 409

Conflicting policy state (2014), or the selected organization is not a root organization for a root-only policy (2015).

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "http://example.com",
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`organization-policies-enforce-twofactor-update.response.409.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-update.response.409.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-update.response.409.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-update.response.409.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-update.response.409.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-update.response.409.success`; boolean, required) — False when the request failed.
  - one of `false`

### 412

If-Policy-Revision does not match (2012).

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "http://example.com",
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`organization-policies-enforce-twofactor-update.response.412.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-update.response.412.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-update.response.412.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-update.response.412.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-update.response.412.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-update.response.412.success`; boolean, required) — False when the request failed.
  - one of `false`

### 413

JSON request body exceeds 65,536 bytes (64 KiB), including whitespace and escapes (2011).

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "http://example.com",
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`organization-policies-enforce-twofactor-update.response.413.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-update.response.413.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-update.response.413.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-update.response.413.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-update.response.413.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-update.response.413.success`; boolean, required) — False when the request failed.
  - one of `false`

### 500

Unexpected dependency failure (777 or 2010).

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "http://example.com",
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`organization-policies-enforce-twofactor-update.response.500.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-update.response.500.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-update.response.500.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-update.response.500.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-update.response.500.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-update.response.500.success`; boolean, required) — False when the request failed.
  - one of `false`

### 503

Required scope or dependency is unavailable (2007); retry later.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "http://example.com",
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

Headers:

- `Retry-After` (`organization-policies-enforce-twofactor-update.response.503.header.Retry-After`; string, optional)

Body:

- `errors` (`organization-policies-enforce-twofactor-update.response.503.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-update.response.503.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-update.response.503.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-update.response.503.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-update.response.503.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-update.response.503.success`; boolean, required) — False when the request failed.
  - one of `false`

### 504

Request deadline exceeded (777 during authorization, 2006 in handlers).

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "http://example.com",
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`organization-policies-enforce-twofactor-update.response.504.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-update.response.504.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-update.response.504.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-update.response.504.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-update.response.504.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-update.response.504.success`; boolean, required) — False when the request failed.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/organization-policies/enforce-twofactor/methods/replace/index.md
