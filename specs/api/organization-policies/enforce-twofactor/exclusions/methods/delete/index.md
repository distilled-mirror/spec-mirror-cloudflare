---
title: "Remove one enforce-twofactor Account exclusion"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Remove one enforce-twofactor Account exclusion

Path: API Reference › Organization Policies › Enforce Twofactor › Exclusions

`DELETE /organizations/{organization_id}/policies/enforce-twofactor/exclusions/{excluded_account_id}`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/policies/enforce-twofactor/exclusions/{excluded_account_id}`

Removes the stored whole-Account exclusion. While the policy is enabled, reconciliation can then require two-factor authentication on the Account.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `organization_id` (`organization-policies-enforce-twofactor-exclusion-delete.path.organization_id`; string, required) — Lowercase hexadecimal tag of the selected root or Sub-Org.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
- `excluded_account_id` (`organization-policies-enforce-twofactor-exclusion-delete.path.excluded_account_id`; string, required) — Lowercase hexadecimal tag of the Account being excluded.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`

## Header parameters

- `If-Policy-Revision` (`organization-policies-enforce-twofactor-exclusion-delete.header.If-Policy-Revision`; integer, required) — Expected local policy edit revision; 0 means no local policy.
  - format: `int64` · minimum: `0`

## Code samples

### cf CLI

```cf
cf organization-policies enforce-twofactor exclusions delete <excluded-account-id> \
    --organization-id <organization-id> \
    --if-policy-revision <if-policy-revision>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/policies/enforce-twofactor/exclusions/$EXCLUDED_ACCOUNT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H "If-Policy-Revision: $IF_POLICY_REVISION"
```

## Responses

### 202

Exclusion intent accepted; matching lock reconciliation is asynchronous.

#### Example

```json
{
  "errors": [],
  "result": {
    "id": "default-deny",
    "revision": 0,
    "status": "pending"
  },
  "success": true
}
```

- `errors` (`organization-policies-enforce-twofactor-exclusion-delete.response.202.errors`; array of object, required) — Empty on success.
  - `code` (`organization-policies-enforce-twofactor-exclusion-delete.response.202.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusion-delete.response.202.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusion-delete.response.202.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusion-delete.response.202.result`; object, required) — Accepted exclusion revision and pending status.
  - `id` (`organization-policies-enforce-twofactor-exclusion-delete.response.202.result.id`; string, required) — Key of the policy whose exclusion intent was accepted.
    - one of `"default-deny"`, `"enforce-twofactor"`
  - `revision` (`organization-policies-enforce-twofactor-exclusion-delete.response.202.result.revision`; integer, required) — Local edit revision after this exclusion write.
    - format: `int64`
  - `status` (`organization-policies-enforce-twofactor-exclusion-delete.response.202.result.status`; string, required) — Pending asynchronous apply or lock release.
    - one of `"pending"`
- `success` (`organization-policies-enforce-twofactor-exclusion-delete.response.202.success`; boolean, required) — True when the exclusion intent write was accepted.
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

- `errors` (`organization-policies-enforce-twofactor-exclusion-delete.response.400.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusion-delete.response.400.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusion-delete.response.400.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusion-delete.response.400.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusion-delete.response.400.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusion-delete.response.400.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-enforce-twofactor-exclusion-delete.response.401.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusion-delete.response.401.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusion-delete.response.401.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusion-delete.response.401.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusion-delete.response.401.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusion-delete.response.401.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-enforce-twofactor-exclusion-delete.response.403.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusion-delete.response.403.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusion-delete.response.403.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusion-delete.response.403.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusion-delete.response.403.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusion-delete.response.403.success`; boolean, required) — False when the request failed.
  - one of `false`

### 404

Selected organization has no local policy of this type (2008).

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

- `errors` (`organization-policies-enforce-twofactor-exclusion-delete.response.404.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusion-delete.response.404.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusion-delete.response.404.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusion-delete.response.404.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusion-delete.response.404.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusion-delete.response.404.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-enforce-twofactor-exclusion-delete.response.412.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusion-delete.response.412.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusion-delete.response.412.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusion-delete.response.412.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusion-delete.response.412.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusion-delete.response.412.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-enforce-twofactor-exclusion-delete.response.500.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusion-delete.response.500.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusion-delete.response.500.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusion-delete.response.500.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusion-delete.response.500.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusion-delete.response.500.success`; boolean, required) — False when the request failed.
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

- `Retry-After` (`organization-policies-enforce-twofactor-exclusion-delete.response.503.header.Retry-After`; string, optional)

Body:

- `errors` (`organization-policies-enforce-twofactor-exclusion-delete.response.503.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusion-delete.response.503.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusion-delete.response.503.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusion-delete.response.503.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusion-delete.response.503.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusion-delete.response.503.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-enforce-twofactor-exclusion-delete.response.504.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusion-delete.response.504.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusion-delete.response.504.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusion-delete.response.504.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusion-delete.response.504.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusion-delete.response.504.success`; boolean, required) — False when the request failed.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/organization-policies/enforce-twofactor/exclusions/methods/delete/index.md
