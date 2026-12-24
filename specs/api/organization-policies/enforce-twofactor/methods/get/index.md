---
title: "Read the enforce-twofactor policy and business progress"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Read the enforce-twofactor policy and business progress

Path: API Reference › Organization Policies › Enforce Twofactor

`GET /organizations/{organization_id}/policies/enforce-twofactor`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/policies/enforce-twofactor`

Only a root organization can own this policy. A Sub-Org reads an inherited read-only summary without the root's Account coverage, revision or progress, or blocked_reason root_organization_required when no root policy is active. The revision field describes the selected Org's local policy, or zero when no local policy exists. When the owner is no longer a root, the response is read-only with blocked_reason organization_path_changed: it keeps the local state and revision for cleanup (disable or exclusion DELETE) and omits coverage and progress, also when the new root has an active policy. Once the moved local policy is disabled under an active root policy, the response is inherited from that root with blocked_reason overlapping_policy.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `organization_id` (`organization-policies-enforce-twofactor-get.path.organization_id`; string, required) — Lowercase hexadecimal tag of the selected root or Sub-Org.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`

## Code samples

### cf CLI

```cf
cf organization-policies enforce-twofactor get <organization-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/policies/enforce-twofactor \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Local or inherited enforce-twofactor policy detail.

#### Example

```json
{
  "errors": [],
  "result": {
    "blocked_reason": "unavailable",
    "calculated_at": "2019-08-24T14:15:22Z",
    "can_enable": true,
    "coverage": {
      "applying_accounts": 0,
      "configured_accounts": 0,
      "excluded_accounts": 0,
      "included_accounts": 0,
      "pending_releases": 0,
      "total_accounts": 0,
      "unknown_accounts": 0
    },
    "effective_policy": {
      "enabled": true,
      "manager": {
        "organization": {
          "id": "stringstringstringstringstringst",
          "name": "string"
        },
        "source": "none"
      },
      "read_only": true,
      "state": "enabled"
    },
    "id": "default-deny",
    "last_completed_scope_sync": "2019-08-24T14:15:22Z",
    "local_policy": {
      "enabled": true,
      "id": "string",
      "state": "enabled"
    },
    "progress_status": "pending",
    "revision": 0
  },
  "success": true
}
```

- `errors` (`organization-policies-enforce-twofactor-get.response.200.errors`; array of object, required) — Empty on success.
  - `code` (`organization-policies-enforce-twofactor-get.response.200.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-get.response.200.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-get.response.200.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-get.response.200.result`; object, required) — Policy detail or an inherited read-only summary.
  - `calculated_at` (`organization-policies-enforce-twofactor-get.response.200.result.calculated_at`; string, required) — Time this business progress snapshot was calculated.
    - format: `date-time`
  - `can_enable` (`organization-policies-enforce-twofactor-get.response.200.result.can_enable`; boolean, required) — Advisory only; the write repeats overlap, scope and Gate checks.
  - `effective_policy` (`organization-policies-enforce-twofactor-get.response.200.result.effective_policy`; object, required) — Effective desired policy state at the selected Org.
    - `enabled` (`organization-policies-enforce-twofactor-get.response.200.result.effective_policy.enabled`; boolean, required) — Whether effective desired policy intent is On.
    - `manager` (`organization-policies-enforce-twofactor-get.response.200.result.effective_policy.manager`; object, required) — Effective policy manager, with permission-gated identity.
      - `source` (`organization-policies-enforce-twofactor-get.response.200.result.effective_policy.manager.source`; string, required) — Whether the policy is managed locally, inherited, or absent.
        - one of `"none"`, `"self"`, `"inherited"`
      - `organization` (`organization-policies-enforce-twofactor-get.response.200.result.effective_policy.manager.organization`; object, optional) — Managing organization, when the viewer may see its identity.
        - `id` (`organization-policies-enforce-twofactor-get.response.200.result.effective_policy.manager.organization.id`; string, required) — Managing organization tag.
          - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
        - `name` (`organization-policies-enforce-twofactor-get.response.200.result.effective_policy.manager.organization.name`; string, optional) — Managing organization name, when available.
    - `read_only` (`organization-policies-enforce-twofactor-get.response.200.result.effective_policy.read_only`; boolean, required) — Whether this caller can edit the policy at the selected Org.
    - `state` (`organization-policies-enforce-twofactor-get.response.200.result.effective_policy.state`; string, required) — Effective policy lifecycle state for this Org.
      - one of `"enabled"`, `"disabling"`, `"disabled"`
  - `id` (`organization-policies-enforce-twofactor-get.response.200.result.id`; string, required) — Stable policy key, not a persisted record identifier.
    - one of `"default-deny"`, `"enforce-twofactor"`
  - `local_policy` (`organization-policies-enforce-twofactor-get.response.200.result.local_policy`; object, required, nullable) — Local retained policy record, or null if absent.
    - `enabled` (`organization-policies-enforce-twofactor-get.response.200.result.local_policy.enabled`; boolean, required) — Whether local desired policy intent is On.
    - `id` (`organization-policies-enforce-twofactor-get.response.200.result.local_policy.id`; string, required) — Local policy record identifier, not the stable policy key.
    - `state` (`organization-policies-enforce-twofactor-get.response.200.result.local_policy.state`; string, required) — Current locally retained policy lifecycle state.
      - one of `"enabled"`, `"disabling"`, `"disabled"`
  - `revision` (`organization-policies-enforce-twofactor-get.response.200.result.revision`; integer, required) — Local edit revision; zero when no local policy exists.
    - format: `int64`
  - `blocked_reason` (`organization-policies-enforce-twofactor-get.response.200.result.blocked_reason`; string, optional) — Advisory reason local enablement is currently unavailable. organization_path_changed with a local_policy marks a moved owner's read-only cleanup view; the revision belongs to that local policy and its manager source self names that retained row, not an active manager.
    - one of `"unavailable"`, `"overlapping_policy"`, `"organization_path_changed"`, `"cleanup_pending"`, `"permission_denied"`, `"root_organization_required"`
  - `coverage` (`organization-policies-enforce-twofactor-get.response.200.result.coverage`; object, optional) — Selected-Org Account counts when a completed scope exists.
    - `applying_accounts` (`organization-policies-enforce-twofactor-get.response.200.result.coverage.applying_accounts`; integer, required) — Accounts with current unconfirmed apply operations.
      - format: `int64`
    - `configured_accounts` (`organization-policies-enforce-twofactor-get.response.200.result.coverage.configured_accounts`; integer, required) — Accounts with a confirmed matching policy setting and lock.
      - format: `int64`
    - `excluded_accounts` (`organization-policies-enforce-twofactor-get.response.200.result.coverage.excluded_accounts`; integer, required) — Known Accounts excluded from this policy.
      - format: `int64`
    - `included_accounts` (`organization-policies-enforce-twofactor-get.response.200.result.coverage.included_accounts`; integer, required) — Known Accounts not excluded from this policy.
      - format: `int64`
    - `pending_releases` (`organization-policies-enforce-twofactor-get.response.200.result.coverage.pending_releases`; integer, required) — Historical policy locks not yet confirmed released.
      - format: `int64`
    - `total_accounts` (`organization-policies-enforce-twofactor-get.response.200.result.coverage.total_accounts`; integer, required) — Known Accounts in the last completed selected-Org scope.
      - format: `int64`
    - `unknown_accounts` (`organization-policies-enforce-twofactor-get.response.200.result.coverage.unknown_accounts`; integer, required) — Accounts whose current policy outcome cannot be confirmed.
      - format: `int64`
  - `last_completed_scope_sync` (`organization-policies-enforce-twofactor-get.response.200.result.last_completed_scope_sync`; string, optional) — Completion time of the last usable Account scope scan.
    - format: `date-time`
  - `progress_status` (`organization-policies-enforce-twofactor-get.response.200.result.progress_status`; string, optional) — Current DB-backed progress for the selected owning Org.
    - one of `"pending"`, `"unknown"`, `"applying"`, `"removing"`, `"up_to_date"`, `"off"`
- `success` (`organization-policies-enforce-twofactor-get.response.200.success`; boolean, required) — True when the detail read succeeded.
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

- `errors` (`organization-policies-enforce-twofactor-get.response.400.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-get.response.400.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-get.response.400.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-get.response.400.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-get.response.400.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-get.response.400.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-enforce-twofactor-get.response.401.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-get.response.401.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-get.response.401.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-get.response.401.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-get.response.401.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-get.response.401.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-enforce-twofactor-get.response.403.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-get.response.403.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-get.response.403.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-get.response.403.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-get.response.403.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-get.response.403.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-enforce-twofactor-get.response.500.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-get.response.500.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-get.response.500.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-get.response.500.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-get.response.500.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-get.response.500.success`; boolean, required) — False when the request failed.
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

- `Retry-After` (`organization-policies-enforce-twofactor-get.response.503.header.Retry-After`; string, optional)

Body:

- `errors` (`organization-policies-enforce-twofactor-get.response.503.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-get.response.503.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-get.response.503.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-get.response.503.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-get.response.503.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-get.response.503.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-enforce-twofactor-get.response.504.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-get.response.504.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-get.response.504.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-get.response.504.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-get.response.504.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-get.response.504.success`; boolean, required) — False when the request failed.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/organization-policies/enforce-twofactor/methods/get/index.md
