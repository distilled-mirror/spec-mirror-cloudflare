---
title: "Patch SCIM Group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Patch SCIM Group

Path: API Reference › SCIM › Groups

`PATCH /accounts/{account_id}/scim/v2/Groups/{group_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/scim/v2/Groups/{group_id}`

Partially updates a SCIM Group via PATCH operations (RFC 7644 Section 3.5.2). Supports add, remove, and replace operations on `members`, `displayName`, and `externalId`. For system groups (prefixed `cloudflare-v1-`), only member management operations are supported.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`scim-groups-patch.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `group_id` (`scim-groups-patch.path.group_id`; string, required) — The group identifier for a SCIM Group resource. For system groups this is prefixed `cloudflare-v1-<permissionGroupTag>`; for custom user groups this is a UUID-style tag.
  - example: `"cloudflare-v1-023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `Operations` (`scim-groups-patch.Operations`; array of object, required) — List of PATCH operations to apply.
  - example: `[{"op":"add","path":"members","value":[{"value":"023e105f4ecef8ad9ca31a8372d0c353"}]}]`
  - `op` (`scim-groups-patch.Operations.op`; string, required) — The operation to perform.
    - one of `"add"`, `"remove"`, `"replace"` · example: `"add"`
  - `path` (`scim-groups-patch.Operations.path`; string, optional) — Attribute path targeted by this operation. Use `members` to modify group membership. May also include a filter expression to target specific members, e.g. `members[value eq "userTag"]`.
    - example: `"members"`
  - `value` (`scim-groups-patch.Operations.value`; one of, optional) — The value(s) for the operation. For member add/replace operations, an array of member value objects. For `displayName` or `externalId` updates, a string value.
    - example: `[{"value":"023e105f4ecef8ad9ca31a8372d0c353"}]`
    - one of the following:
      - `array<unknown>`
        - `value` (`scim-groups-patch.Operations.value.1.value`; string, optional) — The user tag of the member to add or remove.
          - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
      - `string`
- `schemas` (`scim-groups-patch.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:PatchOp"]`

## Example requests

### Add members to group

```json
{
  "Operations": [
    {
      "op": "add",
      "path": "members",
      "value": [
        {
          "value": "023e105f4ecef8ad9ca31a8372d0c353"
        }
      ]
    }
  ],
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:PatchOp"
  ]
}
```

### Remove member from group

```json
{
  "Operations": [
    {
      "op": "remove",
      "path": "members[value eq \"023e105f4ecef8ad9ca31a8372d0c353\"]"
    }
  ],
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:PatchOp"
  ]
}
```

### Replace all members

```json
{
  "Operations": [
    {
      "op": "replace",
      "path": "members",
      "value": [
        {
          "value": "user-tag-1"
        },
        {
          "value": "user-tag-2"
        }
      ]
    }
  ],
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:PatchOp"
  ]
}
```

### Update group name

```json
{
  "Operations": [
    {
      "op": "replace",
      "path": "displayName",
      "value": "New Group Name"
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
cf scim groups edit <group-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/scim/v2/Groups/$GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/scim+json' \
    -d '{"Operations":[{"op":"add","path":"members","value":[{"value":"023e105f4ecef8ad9ca31a8372d0c353"}]}],"schemas":["urn:ietf:params:scim:api:messages:2.0:PatchOp"]}'
```

## Responses

### 200

Patch SCIM Group response

#### Example

```json
{
  "displayName": "Administrators",
  "externalId": "idp-group-456",
  "id": "cloudflare-v1-023e105f4ecef8ad9ca31a8372d0c353",
  "members": [
    {
      "display": "user@example.com",
      "value": "023e105f4ecef8ad9ca31a8372d0c353"
    }
  ],
  "meta": {
    "resourceType": "Group"
  },
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:Group"
  ]
}
```

- `displayName` (`scim-groups-patch.response.200.displayName`; string, required) — A human-readable name for the Group.
  - example: `"Administrators"`
- `id` (`scim-groups-patch.response.200.id`; string, required) — Unique identifier for the Group, assigned by Cloudflare. System groups are prefixed `cloudflare-v1-<permissionGroupTag>`; custom groups use a UUID-style tag.
  - example: `"cloudflare-v1-023e105f4ecef8ad9ca31a8372d0c353"`
- `schemas` (`scim-groups-patch.response.200.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:schemas:core:2.0:Group"]`
- `externalId` (`scim-groups-patch.response.200.externalId`; string, optional) — Identifier for the Group as defined by the provisioning client (IdP).
  - example: `"idp-group-456"`
- `members` (`scim-groups-patch.response.200.members`; array of object, optional) — A list of members of the Group. Only populated for custom (Phase 2) groups on individual GET requests. Each member object contains a `value` (user tag) and optional `display` (email).
  - example: `[{"display":"user@example.com","value":"023e105f4ecef8ad9ca31a8372d0c353"}]`
  - `display` (`scim-groups-patch.response.200.members.display`; string, optional) — The display name (email) of the group member.
    - example: `"user@example.com"`
  - `value` (`scim-groups-patch.response.200.members.value`; string, optional) — The user tag identifier of the group member.
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `meta` (`scim-groups-patch.response.200.meta`; object, optional) — Resource metadata for a SCIM Group.
  - `resourceType` (`scim-groups-patch.response.200.meta.resourceType`; string, optional) — The name of the resource type.
    - example: `"Group"`

### 4XX

Patch SCIM Group response failure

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

- `schemas` (`scim-groups-patch.response.4XX.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:Error"]`
- `status` (`scim-groups-patch.response.4XX.status`; string, required) — The HTTP status code as a string.
  - example: `"400"`
- `detail` (`scim-groups-patch.response.4XX.detail`; string, optional) — A human-readable message describing the error.
  - example: `"Invalid SCIM request: userName is required"`
- `scimType` (`scim-groups-patch.response.4XX.scimType`; string, optional) — A SCIM detail error keyword (RFC 7644 Section 3.12). Only present for specific error conditions (e.g. `uniqueness` for duplicate member).
  - example: `"uniqueness"`


Source: https://docs.cf-api-docs.workers.dev/api/scim/groups/methods/edit/index.md
