---
title: "List account organizations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List account organizations

Path: API Reference › Accounts › Organizations

`GET /accounts/{account_id}/organizations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/organizations`

Retrieve a list of the organizations that "contain" this account or are
managing it.

The returned list will be in order from "root" to "leaf", where the "leaf"
will be the organization that _immediately_ contains the specified
account.

Accepted token permissions (at least one required): `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`Accounts_listAccountOrganizations.path.account_id`; string, required) — The ID of the account whose organizations to list.

## Code samples

### cf CLI

```cf
cf accounts organizations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/organizations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

The request has succeeded.

#### Example

```json
{
  "errors": [],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true,
  "result": [
    {
      "create_time": "2019-08-24T14:15:22Z",
      "id": "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
      "meta": {
        "are_child_accounts_accessible_by_org_members": true,
        "hierarchy_tags": [
          "string"
        ],
        "managed_by": "string",
        "tenant_flags": {
          "account_creation": "string",
          "account_creation_applies_tenant_defaults": "string",
          "account_deletion": "string",
          "account_migration": "string",
          "account_mobility": "string",
          "enterprise_account_creation": "string",
          "enterprise_capability": "string",
          "member_management": "string",
          "sub_org_creation": "string"
        },
        "tenant_type": "string",
        "property1": {},
        "property2": {}
      },
      "name": "string",
      "parent": {
        "id": "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
        "name": "string"
      },
      "profile": {
        "business_address": "string",
        "business_email": "string",
        "business_name": "string",
        "business_phone": "string",
        "external_metadata": "string"
      }
    }
  ]
}
```

- `errors` (`Accounts_listAccountOrganizations.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`Accounts_listAccountOrganizations.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Accounts_listAccountOrganizations.response.200.messages.code`; integer, required)
  - `message` (`Accounts_listAccountOrganizations.response.200.messages.message`; string, required)
- `success` (`Accounts_listAccountOrganizations.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`Accounts_listAccountOrganizations.response.200.result`; array of object, required) — Organizations containing the account, ordered from root to immediate parent.
  - `create_time` (`Accounts_listAccountOrganizations.response.200.result.create_time`; string, required)
    - format: `date-time`
  - `id` (`Accounts_listAccountOrganizations.response.200.result.id`; string, required)
    - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
  - `meta` (`Accounts_listAccountOrganizations.response.200.result.meta`; object, required)
    - `are_child_accounts_accessible_by_org_members` (`Accounts_listAccountOrganizations.response.200.result.meta.are_child_accounts_accessible_by_org_members`; boolean, optional)
    - `hierarchy_tags` (`Accounts_listAccountOrganizations.response.200.result.meta.hierarchy_tags`; array of string, optional) — Ordered chain of organization tags from the root organization down to (and including) this organization itself. Root organizations return a single-element array containing their own tag; sub-organizations return `[rootTag, ...intermediateTags, parentTag, selfTag]`. Useful for constructing authorization scopes that need to cover every ancestor in the hierarchy.
    - `managed_by` (`Accounts_listAccountOrganizations.response.200.result.meta.managed_by`; string, optional)
    - `tenant_flags` (`Accounts_listAccountOrganizations.response.200.result.meta.tenant_flags`; object, optional) — Enable features for Organizations.
      - `account_creation` (`Accounts_listAccountOrganizations.response.200.result.meta.tenant_flags.account_creation`; string, required)
      - `account_creation_applies_tenant_defaults` (`Accounts_listAccountOrganizations.response.200.result.meta.tenant_flags.account_creation_applies_tenant_defaults`; string, required)
      - `account_deletion` (`Accounts_listAccountOrganizations.response.200.result.meta.tenant_flags.account_deletion`; string, required)
      - `account_migration` (`Accounts_listAccountOrganizations.response.200.result.meta.tenant_flags.account_migration`; string, required)
      - `account_mobility` (`Accounts_listAccountOrganizations.response.200.result.meta.tenant_flags.account_mobility`; string, required)
      - `enterprise_account_creation` (`Accounts_listAccountOrganizations.response.200.result.meta.tenant_flags.enterprise_account_creation`; string, required)
      - `enterprise_capability` (`Accounts_listAccountOrganizations.response.200.result.meta.tenant_flags.enterprise_capability`; string, required)
      - `member_management` (`Accounts_listAccountOrganizations.response.200.result.meta.tenant_flags.member_management`; string, required)
      - `sub_org_creation` (`Accounts_listAccountOrganizations.response.200.result.meta.tenant_flags.sub_org_creation`; string, required)
    - `tenant_type` (`Accounts_listAccountOrganizations.response.200.result.meta.tenant_type`; string, optional)
  - `name` (`Accounts_listAccountOrganizations.response.200.result.name`; string, required)
  - `parent` (`Accounts_listAccountOrganizations.response.200.result.parent`; object, optional)
    - `id` (`Accounts_listAccountOrganizations.response.200.result.parent.id`; string, required)
      - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
    - `name` (`Accounts_listAccountOrganizations.response.200.result.parent.name`; string, required)
  - `profile` (`Accounts_listAccountOrganizations.response.200.result.profile`; object, optional)
    - `business_address` (`Accounts_listAccountOrganizations.response.200.result.profile.business_address`; string, required)
    - `business_email` (`Accounts_listAccountOrganizations.response.200.result.profile.business_email`; string, required)
    - `business_name` (`Accounts_listAccountOrganizations.response.200.result.profile.business_name`; string, required)
    - `business_phone` (`Accounts_listAccountOrganizations.response.200.result.profile.business_phone`; string, required)
    - `external_metadata` (`Accounts_listAccountOrganizations.response.200.result.profile.external_metadata`; string, required)

### 4XX

The request failed due to a client error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`Accounts_listAccountOrganizations.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Accounts_listAccountOrganizations.response.4XX.errors.code`; integer, required)
  - `message` (`Accounts_listAccountOrganizations.response.4XX.errors.message`; string, required)
- `messages` (`Accounts_listAccountOrganizations.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Accounts_listAccountOrganizations.response.4XX.messages.code`; integer, required)
  - `message` (`Accounts_listAccountOrganizations.response.4XX.messages.message`; string, required)
- `success` (`Accounts_listAccountOrganizations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Accounts_listAccountOrganizations.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

### 5XX

The request failed due to a server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`Accounts_listAccountOrganizations.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Accounts_listAccountOrganizations.response.5XX.errors.code`; integer, required)
  - `message` (`Accounts_listAccountOrganizations.response.5XX.errors.message`; string, required)
- `messages` (`Accounts_listAccountOrganizations.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Accounts_listAccountOrganizations.response.5XX.messages.code`; integer, required)
  - `message` (`Accounts_listAccountOrganizations.response.5XX.messages.message`; string, required)
- `success` (`Accounts_listAccountOrganizations.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Accounts_listAccountOrganizations.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/accounts/organizations/methods/list/index.md
