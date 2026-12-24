---
title: "List supported organization policies"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List supported organization policies

Path: API Reference › Organization Policies

`GET /organizations/{organization_id}/policies`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/policies`

Lists the fully mounted policy types for the selected organization, including local and inherited state without exposing Account coverage. When the selected Org moved after storing a local policy, that policy is listed read-only with its local_state and source self (its own retained row, not an active manager), so the owner can clean it up, also when an active ancestor is on the new path; the ancestor is not shown. A moved Disabled policy under an active ancestor is listed as a Disabled local_state under the inherited policy, and a moved ancestor's Disabled row is ignored. The collection carries no revision; read it from the policy detail. Other ambiguous policy state, including a moved ancestor row that is still active, returns 503.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `organization_id` (`organization-policies-list.path.organization_id`; string, required) — Lowercase hexadecimal tag of the selected root or Sub-Org.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`

## Code samples

### cf CLI

```cf
cf organization-policies list \
    --organization-id <organization-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/policies \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Supported policies for the selected organization.

#### Example

```json
{
  "errors": [],
  "result": {
    "policies": [
      {
        "editable": true,
        "effective_manager": {
          "organization": {
            "id": "stringstringstringstringstringst",
            "name": "string"
          },
          "source": "none"
        },
        "id": "default-deny",
        "inherited_state": "enabled",
        "local_state": "enabled"
      }
    ]
  },
  "success": true
}
```

- `errors` (`organization-policies-list.response.200.errors`; array of object, required) — Empty on success.
  - `code` (`organization-policies-list.response.200.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-list.response.200.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-list.response.200.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-list.response.200.result`; object, required) — Supported policy types and safe local/inherited summaries.
  - `policies` (`organization-policies-list.response.200.result.policies`; array of object, required) — Policy types with complete handlers mounted on this API.
    - `editable` (`organization-policies-list.response.200.result.policies.editable`; boolean, required) — Whether the selected Org is eligible for local edits by this caller.
    - `effective_manager` (`organization-policies-list.response.200.result.policies.effective_manager`; object, required) — Effective owner without exposing private Account coverage.
      - `source` (`organization-policies-list.response.200.result.policies.effective_manager.source`; string, required) — Whether the policy is managed locally, inherited, or absent.
        - one of `"none"`, `"self"`, `"inherited"`
      - `organization` (`organization-policies-list.response.200.result.policies.effective_manager.organization`; object, optional) — Managing organization, when the viewer may see its identity.
        - `id` (`organization-policies-list.response.200.result.policies.effective_manager.organization.id`; string, required) — Managing organization tag.
          - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
        - `name` (`organization-policies-list.response.200.result.policies.effective_manager.organization.name`; string, optional) — Managing organization name, when available.
    - `id` (`organization-policies-list.response.200.result.policies.id`; string, required) — Supported policy key.
      - one of `"default-deny"`, `"enforce-twofactor"`
    - `inherited_state` (`organization-policies-list.response.200.result.policies.inherited_state`; string, required, nullable) — Active ancestor state, or null when not inherited.
      - one of `"enabled"`, `"disabling"`, `"disabled"`, `null`
    - `local_state` (`organization-policies-list.response.200.result.policies.local_state`; string, required, nullable) — Local retained state, or null if no local policy exists.
      - one of `"enabled"`, `"disabling"`, `"disabled"`, `null`
- `success` (`organization-policies-list.response.200.success`; boolean, required) — True when the collection read succeeded.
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

- `errors` (`organization-policies-list.response.400.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-list.response.400.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-list.response.400.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-list.response.400.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-list.response.400.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-list.response.400.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-list.response.401.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-list.response.401.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-list.response.401.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-list.response.401.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-list.response.401.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-list.response.401.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-list.response.403.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-list.response.403.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-list.response.403.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-list.response.403.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-list.response.403.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-list.response.403.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-list.response.500.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-list.response.500.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-list.response.500.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-list.response.500.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-list.response.500.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-list.response.500.success`; boolean, required) — False when the request failed.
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

- `Retry-After` (`organization-policies-list.response.503.header.Retry-After`; string, optional)

Body:

- `errors` (`organization-policies-list.response.503.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-list.response.503.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-list.response.503.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-list.response.503.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-list.response.503.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-list.response.503.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-list.response.504.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-list.response.504.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-list.response.504.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-list.response.504.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-list.response.504.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-list.response.504.success`; boolean, required) — False when the request failed.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/organization-policies/methods/list/index.md
