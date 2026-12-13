---
title: "Create SCIM User"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create SCIM User

Path: API Reference › SCIM › Users

`POST /accounts/{account_id}/scim/v2/Users`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/scim/v2/Users`

Provisions a new account member via SCIM. The `userName` field must be a valid email address and must match the primary email in `emails`. The account must be an Enterprise account with SCIM entitlements enabled.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`scim-users-create.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Request body

_Required._

- `active` (`scim-users-create.active`; boolean, required) — A Boolean value indicating the user's administrative status. Must be `true` for user creation.
  - example: `true`
- `emails` (`scim-users-create.emails`; array of object, required) — Email addresses for the user. The primary email must match `userName`.
  - `value` (`scim-users-create.emails.value`; string, required) — The email address value.
    - format: `email` · example: `"user@example.com"`
  - `primary` (`scim-users-create.emails.primary`; boolean, optional) — A Boolean value indicating the preferred email address.
    - example: `true`
  - `type` (`scim-users-create.emails.type`; string, optional) — A label indicating the attribute's function, e.g., "work" or "home".
    - example: `"work"`
- `schemas` (`scim-users-create.schemas`; array of string, required) — Must contain `urn:ietf:params:scim:schemas:core:2.0:User`.
  - example: `["urn:ietf:params:scim:schemas:core:2.0:User"]`
- `userName` (`scim-users-create.userName`; string, required) — Unique identifier for the user, equal to the user's email address.
  - format: `email` · example: `"user@example.com"`
- `displayName` (`scim-users-create.displayName`; string, optional) — The name of the user, suitable for display to end-users. If not explicitly set, falls back to the formatted name or userName.
  - example: `"Jane Smith"`
- `externalId` (`scim-users-create.externalId`; string, optional) — An identifier for the user as defined by the provisioning client (IdP). This value is stored and returned but not interpreted by Cloudflare.
  - example: `"idp-user-abc123"`
- `name` (`scim-users-create.name`; object, optional) — The components of the user's real name.
  - `familyName` (`scim-users-create.name.familyName`; string, optional) — The family name (last name) of the user.
    - example: `"Smith"`
  - `givenName` (`scim-users-create.name.givenName`; string, optional) — The given name (first name) of the user.
    - example: `"Jane"`

## Example request

```json
{
  "active": true,
  "displayName": "Jane Smith",
  "emails": [
    {
      "primary": true,
      "type": "work",
      "value": "user@example.com"
    }
  ],
  "externalId": "idp-user-abc123",
  "name": {
    "familyName": "Smith",
    "givenName": "Jane"
  },
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:User"
  ],
  "userName": "user@example.com"
}
```

## Code samples

### cf CLI

```cf
cf scim users create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/scim/v2/Users \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/scim+json' \
    -d '{"active":true,"emails":[{"value":"user@example.com"}],"schemas":["urn:ietf:params:scim:schemas:core:2.0:User"],"userName":"user@example.com"}'
```

## Responses

### 201

Create SCIM User response

#### Example

```json
{
  "active": true,
  "displayName": "Jane Smith",
  "emails": [
    {
      "primary": true,
      "type": "work",
      "value": "user@example.com"
    }
  ],
  "externalId": "idp-user-abc123",
  "groups": [
    "cloudflare-v1-023e105f4ecef8ad9ca31a8372d0c353"
  ],
  "id": "023e105f4ecef8ad9ca31a8372d0c353",
  "meta": {
    "resourceType": "User"
  },
  "name": {
    "familyName": "Smith",
    "formatted": "Jane Smith",
    "givenName": "Jane"
  },
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:User"
  ],
  "userName": "user@example.com"
}
```

- `active` (`scim-users-create.response.201.active`; boolean, required) — A Boolean value indicating the user's administrative status. Set to `false` to deprovision the user, removing their membership from the account.
  - example: `true`
- `id` (`scim-users-create.response.201.id`; string, required) — Unique identifier for the user, assigned by Cloudflare (user tag).
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `schemas` (`scim-users-create.response.201.schemas`; array of string, required) — Must contain `urn:ietf:params:scim:schemas:core:2.0:User`.
  - example: `["urn:ietf:params:scim:schemas:core:2.0:User"]`
- `userName` (`scim-users-create.response.201.userName`; string, required) — Unique identifier for the user, equal to the user's email address.
  - format: `email` · example: `"user@example.com"`
- `displayName` (`scim-users-create.response.201.displayName`; string, optional) — The display name shown for the user. Falls back to formatted name or userName if not set.
  - example: `"Jane Smith"`
- `emails` (`scim-users-create.response.201.emails`; array of object, optional) — Always contains a single primary work email matching `userName`.
  - `value` (`scim-users-create.response.201.emails.value`; string, required) — The email address value.
    - format: `email` · example: `"user@example.com"`
  - `primary` (`scim-users-create.response.201.emails.primary`; boolean, optional) — A Boolean value indicating the preferred email address.
    - example: `true`
  - `type` (`scim-users-create.response.201.emails.type`; string, optional) — A label indicating the attribute's function, e.g., "work" or "home".
    - example: `"work"`
- `externalId` (`scim-users-create.response.201.externalId`; string, optional) — An identifier for the user as defined by the provisioning client (IdP). This value is stored and returned but not interpreted by Cloudflare.
  - example: `"idp-user-abc123"`
- `groups` (`scim-users-create.response.201.groups`; array of string, optional) — A list of group identifiers to which the user belongs. Includes both system group tags (prefixed `cloudflare-v1-`) and custom user group tags.
  - example: `["cloudflare-v1-023e105f4ecef8ad9ca31a8372d0c353"]`
- `meta` (`scim-users-create.response.201.meta`; object, optional) — Resource metadata for a SCIM User.
  - `resourceType` (`scim-users-create.response.201.meta.resourceType`; string, optional) — The name of the resource type.
    - example: `"User"`
- `name` (`scim-users-create.response.201.name`; object, optional) — The components of the user's real name.
  - `familyName` (`scim-users-create.response.201.name.familyName`; string, optional) — The family name (last name) of the user.
    - example: `"Smith"`
  - `formatted` (`scim-users-create.response.201.name.formatted`; string, optional) — The full name, including all middle names, titles, and suffixes as appropriate, formatted for display.
    - example: `"Jane Smith"`
  - `givenName` (`scim-users-create.response.201.name.givenName`; string, optional) — The given name (first name) of the user.
    - example: `"Jane"`

### 4XX

Create SCIM User response failure

#### Example

```json
{
  "detail": "Invalid SCIM request: userName is required",
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:Error"
  ],
  "scimType": "uniqueness",
  "status": "400"
}
```

- `schemas` (`scim-users-create.response.4XX.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:Error"]`
- `status` (`scim-users-create.response.4XX.status`; string, required) — The HTTP status code as a string.
  - example: `"400"`
- `detail` (`scim-users-create.response.4XX.detail`; string, optional) — A human-readable message describing the error.
  - example: `"Invalid SCIM request: userName is required"`
- `scimType` (`scim-users-create.response.4XX.scimType`; string, optional) — A SCIM detail error keyword (RFC 7644 Section 3.12). Only present for specific error conditions (e.g. `uniqueness` for duplicate member).
  - example: `"uniqueness"`


Source: https://docs.cf-api-docs.workers.dev/api/scim/users/methods/create/index.md
