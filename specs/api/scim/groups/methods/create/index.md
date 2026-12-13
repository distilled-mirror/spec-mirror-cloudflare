---
title: "Create SCIM Group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create SCIM Group

Path: API Reference › SCIM › Groups

`POST /accounts/{account_id}/scim/v2/Groups`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/scim/v2/Groups`

Creates a new SCIM Group (user group) for the account. The `displayName` must not be empty and must not begin with `CF` (reserved for system groups).

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`scim-groups-create.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Request body

_Required._

- `displayName` (`scim-groups-create.displayName`; string, required) — A human-readable name for the Group. REQUIRED. Must not start with `CF` (reserved prefix for Cloudflare-managed virtual groups).
  - example: `"My IdP Group"`
- `externalId` (`scim-groups-create.externalId`; string, optional) — Identifier for the Group as defined by the provisioning client (IdP).
  - example: `"idp-group-456"`

## Example request

```json
{
  "displayName": "My IdP Group",
  "externalId": "idp-group-456"
}
```

## Code samples

### cf CLI

```cf
cf scim groups create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/scim/v2/Groups \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/scim+json' \
    -d '{"displayName":"My IdP Group"}'
```

## Responses

### 201

Create SCIM Group response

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

- `displayName` (`scim-groups-create.response.201.displayName`; string, required) — A human-readable name for the Group.
  - example: `"Administrators"`
- `id` (`scim-groups-create.response.201.id`; string, required) — Unique identifier for the Group, assigned by Cloudflare. System groups are prefixed `cloudflare-v1-<permissionGroupTag>`; custom groups use a UUID-style tag.
  - example: `"cloudflare-v1-023e105f4ecef8ad9ca31a8372d0c353"`
- `schemas` (`scim-groups-create.response.201.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:schemas:core:2.0:Group"]`
- `externalId` (`scim-groups-create.response.201.externalId`; string, optional) — Identifier for the Group as defined by the provisioning client (IdP).
  - example: `"idp-group-456"`
- `members` (`scim-groups-create.response.201.members`; array of object, optional) — A list of members of the Group. Only populated for custom (Phase 2) groups on individual GET requests. Each member object contains a `value` (user tag) and optional `display` (email).
  - example: `[{"display":"user@example.com","value":"023e105f4ecef8ad9ca31a8372d0c353"}]`
  - `display` (`scim-groups-create.response.201.members.display`; string, optional) — The display name (email) of the group member.
    - example: `"user@example.com"`
  - `value` (`scim-groups-create.response.201.members.value`; string, optional) — The user tag identifier of the group member.
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `meta` (`scim-groups-create.response.201.meta`; object, optional) — Resource metadata for a SCIM Group.
  - `resourceType` (`scim-groups-create.response.201.meta.resourceType`; string, optional) — The name of the resource type.
    - example: `"Group"`

### 4XX

Create SCIM Group response failure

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

- `schemas` (`scim-groups-create.response.4XX.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:Error"]`
- `status` (`scim-groups-create.response.4XX.status`; string, required) — The HTTP status code as a string.
  - example: `"400"`
- `detail` (`scim-groups-create.response.4XX.detail`; string, optional) — A human-readable message describing the error.
  - example: `"Invalid SCIM request: userName is required"`
- `scimType` (`scim-groups-create.response.4XX.scimType`; string, optional) — A SCIM detail error keyword (RFC 7644 Section 3.12). Only present for specific error conditions (e.g. `uniqueness` for duplicate member).
  - example: `"uniqueness"`


Source: https://docs.cf-api-docs.workers.dev/api/scim/groups/methods/create/index.md
