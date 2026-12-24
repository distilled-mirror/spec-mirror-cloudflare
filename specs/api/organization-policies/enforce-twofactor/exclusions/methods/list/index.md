---
title: "Page enforce-twofactor whole-Account exclusions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Page enforce-twofactor whole-Account exclusions

Path: API Reference › Organization Policies › Enforce Twofactor › Exclusions

`GET /organizations/{organization_id}/policies/enforce-twofactor/exclusions`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/policies/enforce-twofactor/exclusions`

Pages exclusions stored at the selected owning root organization, including moved-out Accounts marked in_scope:false, from a fresh completed scope.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `organization_id` (`organization-policies-enforce-twofactor-exclusions-list.path.organization_id`; string, required) — Lowercase hexadecimal tag of the selected root or Sub-Org.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`

## Query parameters

- `page_size` (`organization-policies-enforce-twofactor-exclusions-list.query.page_size`; integer, optional) — Maximum number of Accounts to return per page.
  - maximum: `100` · minimum: `1` · default: `100`
- `page_token` (`organization-policies-enforce-twofactor-exclusions-list.query.page_token`; string, optional) — Opaque continuation cursor; restart after policy or scope changes.

## Code samples

### cf CLI

```cf
cf organization-policies enforce-twofactor exclusions list \
    --organization-id <organization-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/policies/enforce-twofactor/exclusions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Stored exclusions, including moved-out Accounts.

#### Example

```json
{
  "errors": [],
  "result": {
    "accounts": [
      {
        "account_id": "stringstringstringstringstringst",
        "in_scope": true
      }
    ]
  },
  "result_info": {
    "count": 0,
    "cursor": "string",
    "per_page": 0
  },
  "success": true
}
```

- `errors` (`organization-policies-enforce-twofactor-exclusions-list.response.200.errors`; array of object, required) — Empty on success.
  - `code` (`organization-policies-enforce-twofactor-exclusions-list.response.200.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusions-list.response.200.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusions-list.response.200.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusions-list.response.200.result`; object, required) — Stored exclusions owned by the selected Org.
  - `accounts` (`organization-policies-enforce-twofactor-exclusions-list.response.200.result.accounts`; array of object, required) — Whole-Account exclusions on this page.
    - `account_id` (`organization-policies-enforce-twofactor-exclusions-list.response.200.result.accounts.account_id`; string, required) — Excluded Account tag.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
    - `in_scope` (`organization-policies-enforce-twofactor-exclusions-list.response.200.result.accounts.in_scope`; boolean, required) — Whether the excluded Account is still in the selected subtree.
- `result_info` (`organization-policies-enforce-twofactor-exclusions-list.response.200.result_info`; object, required) — Count, page size and continuation cursor for this page.
  - `count` (`organization-policies-enforce-twofactor-exclusions-list.response.200.result_info.count`; integer, required) — Number of Accounts returned in this page.
  - `cursor` (`organization-policies-enforce-twofactor-exclusions-list.response.200.result_info.cursor`; string, required) — Opaque continuation cursor; empty when no more pages remain.
  - `per_page` (`organization-policies-enforce-twofactor-exclusions-list.response.200.result_info.per_page`; integer, required) — Maximum requested page size.
- `success` (`organization-policies-enforce-twofactor-exclusions-list.response.200.success`; boolean, required) — True when exclusion listing succeeded.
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

- `errors` (`organization-policies-enforce-twofactor-exclusions-list.response.400.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusions-list.response.400.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusions-list.response.400.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusions-list.response.400.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusions-list.response.400.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusions-list.response.400.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-enforce-twofactor-exclusions-list.response.401.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusions-list.response.401.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusions-list.response.401.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusions-list.response.401.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusions-list.response.401.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusions-list.response.401.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-enforce-twofactor-exclusions-list.response.403.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusions-list.response.403.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusions-list.response.403.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusions-list.response.403.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusions-list.response.403.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusions-list.response.403.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-enforce-twofactor-exclusions-list.response.404.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusions-list.response.404.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusions-list.response.404.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusions-list.response.404.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusions-list.response.404.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusions-list.response.404.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-enforce-twofactor-exclusions-list.response.500.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusions-list.response.500.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusions-list.response.500.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusions-list.response.500.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusions-list.response.500.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusions-list.response.500.success`; boolean, required) — False when the request failed.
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

- `Retry-After` (`organization-policies-enforce-twofactor-exclusions-list.response.503.header.Retry-After`; string, optional)

Body:

- `errors` (`organization-policies-enforce-twofactor-exclusions-list.response.503.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusions-list.response.503.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusions-list.response.503.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusions-list.response.503.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusions-list.response.503.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusions-list.response.503.success`; boolean, required) — False when the request failed.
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

- `errors` (`organization-policies-enforce-twofactor-exclusions-list.response.504.errors`; array of object, required) — At least one error on a failed request.
  - `code` (`organization-policies-enforce-twofactor-exclusions-list.response.504.errors.code`; integer, required) — Existing read/auth codes include 444, 777 and 2004-2012. Proposed enable Gate and conflict codes are 2013 and 2014; 2015 rejects a root-only policy enable on a Sub-Org.
  - `message` (`organization-policies-enforce-twofactor-exclusions-list.response.504.errors.message`; string, required) — Safe human-readable explanation of the error.
  - `documentation_url` (`organization-policies-enforce-twofactor-exclusions-list.response.504.errors.documentation_url`; string, optional) — Absolute documentation link when supplied by the error path; shared authentication and collection errors can omit it.
    - format: `uri`
- `result` (`organization-policies-enforce-twofactor-exclusions-list.response.504.result`; object, required, nullable) — Null on failure.
- `success` (`organization-policies-enforce-twofactor-exclusions-list.response.504.success`; boolean, required) — False when the request failed.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/organization-policies/enforce-twofactor/exclusions/methods/list/index.md
