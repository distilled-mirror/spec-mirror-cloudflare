---
title: "Patch SCIM User"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Patch SCIM User

Path: API Reference › SCIM › Users

`PATCH /accounts/{account_id}/scim/v2/Users/{user_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/scim/v2/Users/{user_id}`

Partially updates a SCIM User via PATCH operations (RFC 7644 Section 3.5.2). Supports updating `userName`, `name.givenName`, `name.familyName`, and `active`. Setting `active: false` deprovisions the user (removes them from the account). For IdP compatibility, `emails[type eq "work"].value` is also accepted as an alias for `userName`.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`scim-users-patch.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `user_id` (`scim-users-patch.path.user_id`; string, required) — The user tag identifying a SCIM User resource (account member).
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `Operations` (`scim-users-patch.Operations`; array of object, required) — List of PATCH operations to apply.
  - example: `[{"op":"replace","value":{"active":false}}]`
  - `op` (`scim-users-patch.Operations.op`; string, required) — The operation to perform. Only `replace` is currently supported; `add` and `remove` are accepted without error but have no effect. Matched case-insensitively.
    - one of `"add"`, `"remove"`, `"replace"` · example: `"replace"`
  - `path` (`scim-users-patch.Operations.path`; string, optional) — Attribute path targeted by this operation. When absent, `value` must be a singular complex attribute.
    - example: `"active"`
  - `value` (`scim-users-patch.Operations.value`; one of, optional) — The value(s) for the operation. For `replace` without a path, this should be an object of attribute name/value pairs. For member path operations, this should be an array of member value objects. For `replace` with a path, this is the new value of the targeted attribute.
    - example: `{"active":false}`
    - one of the following: `object`, `array<object>`, `boolean`, `string`
- `schemas` (`scim-users-patch.schemas`; array of string, required) — Must contain `urn:ietf:params:scim:api:messages:2.0:PatchOp`.
  - example: `["urn:ietf:params:scim:api:messages:2.0:PatchOp"]`

## Example requests

### Path-based style

```json
{
  "Operations": [
    {
      "op": "replace",
      "path": "active",
      "value": false
    }
  ],
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:PatchOp"
  ]
}
```

### Value-object style (no path)

```json
{
  "Operations": [
    {
      "op": "replace",
      "value": {
        "active": false
      }
    }
  ],
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:PatchOp"
  ]
}
```

## Code samples

### cf CLI

```cf
cf scim users edit <user-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/scim/v2/Users/$USER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/scim+json' \
    -d '{"Operations":[{"op":"replace","path":"active","value":false}],"schemas":["urn:ietf:params:scim:api:messages:2.0:PatchOp"]}'
```

## Responses

### 200

Patch SCIM User response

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

- `active` (`scim-users-patch.response.200.active`; boolean, required) — A Boolean value indicating the user's administrative status. Set to `false` to deprovision the user, removing their membership from the account.
  - example: `true`
- `id` (`scim-users-patch.response.200.id`; string, required) — Unique identifier for the user, assigned by Cloudflare (user tag).
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `schemas` (`scim-users-patch.response.200.schemas`; array of string, required) — Must contain `urn:ietf:params:scim:schemas:core:2.0:User`.
  - example: `["urn:ietf:params:scim:schemas:core:2.0:User"]`
- `userName` (`scim-users-patch.response.200.userName`; string, required) — Unique identifier for the user, equal to the user's email address.
  - format: `email` · example: `"user@example.com"`
- `displayName` (`scim-users-patch.response.200.displayName`; string, optional) — The display name shown for the user. Falls back to formatted name or userName if not set.
  - example: `"Jane Smith"`
- `emails` (`scim-users-patch.response.200.emails`; array of object, optional) — Always contains a single primary work email matching `userName`.
  - `value` (`scim-users-patch.response.200.emails.value`; string, required) — The email address value.
    - format: `email` · example: `"user@example.com"`
  - `primary` (`scim-users-patch.response.200.emails.primary`; boolean, optional) — A Boolean value indicating the preferred email address.
    - example: `true`
  - `type` (`scim-users-patch.response.200.emails.type`; string, optional) — A label indicating the attribute's function, e.g., "work" or "home".
    - example: `"work"`
- `externalId` (`scim-users-patch.response.200.externalId`; string, optional) — An identifier for the user as defined by the provisioning client (IdP). This value is stored and returned but not interpreted by Cloudflare.
  - example: `"idp-user-abc123"`
- `groups` (`scim-users-patch.response.200.groups`; array of string, optional) — A list of group identifiers to which the user belongs. Includes both system group tags (prefixed `cloudflare-v1-`) and custom user group tags.
  - example: `["cloudflare-v1-023e105f4ecef8ad9ca31a8372d0c353"]`
- `meta` (`scim-users-patch.response.200.meta`; object, optional) — Resource metadata for a SCIM User.
  - `resourceType` (`scim-users-patch.response.200.meta.resourceType`; string, optional) — The name of the resource type.
    - example: `"User"`
- `name` (`scim-users-patch.response.200.name`; object, optional) — The components of the user's real name.
  - `familyName` (`scim-users-patch.response.200.name.familyName`; string, optional) — The family name (last name) of the user.
    - example: `"Smith"`
  - `formatted` (`scim-users-patch.response.200.name.formatted`; string, optional) — The full name, including all middle names, titles, and suffixes as appropriate, formatted for display.
    - example: `"Jane Smith"`
  - `givenName` (`scim-users-patch.response.200.name.givenName`; string, optional) — The given name (first name) of the user.
    - example: `"Jane"`

### 4XX

Patch SCIM User response failure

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

- `schemas` (`scim-users-patch.response.4XX.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:Error"]`
- `status` (`scim-users-patch.response.4XX.status`; string, required) — The HTTP status code as a string.
  - example: `"400"`
- `detail` (`scim-users-patch.response.4XX.detail`; string, optional) — A human-readable message describing the error.
  - example: `"Invalid SCIM request: userName is required"`
- `scimType` (`scim-users-patch.response.4XX.scimType`; string, optional) — A SCIM detail error keyword (RFC 7644 Section 3.12). Only present for specific error conditions (e.g. `uniqueness` for duplicate member).
  - example: `"uniqueness"`


Source: https://docs.cf-api-docs.workers.dev/api/scim/users/methods/edit/index.md
