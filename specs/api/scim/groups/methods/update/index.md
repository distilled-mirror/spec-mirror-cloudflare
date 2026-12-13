---
title: "Replace SCIM Group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace SCIM Group

Path: API Reference › SCIM › Groups

`PUT /accounts/{account_id}/scim/v2/Groups/{group_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/scim/v2/Groups/{group_id}`

Replaces the mutable attributes of a SCIM Group (RFC 7644 Section 3.5.1), including its complete member set. Omitting `externalId` clears it, and omitting `members` replaces the member set with an empty list. For system groups (prefixed `cloudflare-v1-`), only the member set is replaced.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`scim-groups-put.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `group_id` (`scim-groups-put.path.group_id`; string, required) — The group identifier for a SCIM Group resource. For system groups this is prefixed `cloudflare-v1-<permissionGroupTag>`; for custom user groups this is a UUID-style tag.
  - example: `"cloudflare-v1-023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `displayName` (`scim-groups-put.displayName`; string, required) — A human-readable name for the Group.
  - example: `"My IdP Group"`
- `schemas` (`scim-groups-put.schemas`; array of string, required) — Must contain `urn:ietf:params:scim:schemas:core:2.0:Group`.
  - example: `["urn:ietf:params:scim:schemas:core:2.0:Group"]`
- `externalId` (`scim-groups-put.externalId`; string, optional) — Identifier for the Group as defined by the provisioning client (IdP). Omission clears the existing value.
  - example: `"idp-group-456"`
- `members` (`scim-groups-put.members`; array of object, optional) — The complete replacement member set. Omission is treated as an empty list.
  - `value` (`scim-groups-put.members.value`; string, optional) — The user tag of the member to add or remove.
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Example request

```json
{
  "displayName": "My IdP Group",
  "externalId": "idp-group-456",
  "members": [
    {
      "value": "023e105f4ecef8ad9ca31a8372d0c353"
    }
  ],
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:Group"
  ]
}
```

## Code samples

### cf CLI

```cf
cf scim groups update <group-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/scim/v2/Groups/$GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/scim+json' \
    -d '{"displayName":"My IdP Group","schemas":["urn:ietf:params:scim:schemas:core:2.0:Group"]}'
```

## Responses

### 200

Replace SCIM Group response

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

- `displayName` (`scim-groups-put.response.200.displayName`; string, required) — A human-readable name for the Group.
  - example: `"Administrators"`
- `id` (`scim-groups-put.response.200.id`; string, required) — Unique identifier for the Group, assigned by Cloudflare. System groups are prefixed `cloudflare-v1-<permissionGroupTag>`; custom groups use a UUID-style tag.
  - example: `"cloudflare-v1-023e105f4ecef8ad9ca31a8372d0c353"`
- `schemas` (`scim-groups-put.response.200.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:schemas:core:2.0:Group"]`
- `externalId` (`scim-groups-put.response.200.externalId`; string, optional) — Identifier for the Group as defined by the provisioning client (IdP).
  - example: `"idp-group-456"`
- `members` (`scim-groups-put.response.200.members`; array of object, optional) — A list of members of the Group. Only populated for custom (Phase 2) groups on individual GET requests. Each member object contains a `value` (user tag) and optional `display` (email).
  - example: `[{"display":"user@example.com","value":"023e105f4ecef8ad9ca31a8372d0c353"}]`
  - `display` (`scim-groups-put.response.200.members.display`; string, optional) — The display name (email) of the group member.
    - example: `"user@example.com"`
  - `value` (`scim-groups-put.response.200.members.value`; string, optional) — The user tag identifier of the group member.
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `meta` (`scim-groups-put.response.200.meta`; object, optional) — Resource metadata for a SCIM Group.
  - `resourceType` (`scim-groups-put.response.200.meta.resourceType`; string, optional) — The name of the resource type.
    - example: `"Group"`

### 4XX

Replace SCIM Group response failure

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

- `schemas` (`scim-groups-put.response.4XX.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:Error"]`
- `status` (`scim-groups-put.response.4XX.status`; string, required) — The HTTP status code as a string.
  - example: `"400"`
- `detail` (`scim-groups-put.response.4XX.detail`; string, optional) — A human-readable message describing the error.
  - example: `"Invalid SCIM request: userName is required"`
- `scimType` (`scim-groups-put.response.4XX.scimType`; string, optional) — A SCIM detail error keyword (RFC 7644 Section 3.12). Only present for specific error conditions (e.g. `uniqueness` for duplicate member).
  - example: `"uniqueness"`


Source: https://docs.cf-api-docs.workers.dev/api/scim/groups/methods/update/index.md
