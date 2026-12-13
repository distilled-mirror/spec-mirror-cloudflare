---
title: "List SCIM Groups"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List SCIM Groups

Path: API Reference › SCIM › Groups

`GET /accounts/{account_id}/scim/v2/Groups`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/scim/v2/Groups`

Lists SCIM Group resources for the account. Returns both system groups (backed by Cloudflare permission groups, prefixed `cloudflare-v1-`) and custom user groups. Supports filtering by `displayName` using SCIM filter syntax.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`, `Account Settings Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`scim-groups-list.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Query parameters

- `startIndex` (`scim-groups-list.query.startIndex`; integer, optional) — The 1-based index of the first result in the current set of list results. Values less than 1 are treated as 1.
  - minimum: `1` · default: `1`
- `count` (`scim-groups-list.query.count`; integer, optional) — Specifies the desired maximum number of query results per page.
  - minimum: `0`
- `filter` (`scim-groups-list.query.filter`; string, optional) — SCIM filter expression (RFC 7644 Section 3.4.2.2). Only `displayName eq "value"` is supported.
  - example: `"displayName eq \"My Group\""`

## Code samples

### cf CLI

```cf
cf scim groups list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/scim/v2/Groups \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List SCIM Groups response

#### Example

```json
{
  "Resources": [
    {
      "displayName": "Administrators",
      "externalId": "idp-group-456",
      "id": "cloudflare-v1-023e105f4ecef8ad9ca31a8372d0c353",
      "meta": {
        "resourceType": "Group"
      },
      "schemas": [
        "urn:ietf:params:scim:schemas:core:2.0:Group"
      ]
    }
  ],
  "itemsPerPage": 5,
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:ListResponse"
  ],
  "startIndex": 1,
  "totalResults": 5
}
```

- `Resources` (`scim-groups-list.response.200.Resources`; array of object, required)
  - `displayName` (`scim-groups-list.response.200.Resources.displayName`; string, required) — A human-readable name for the Group.
    - example: `"Administrators"`
  - `id` (`scim-groups-list.response.200.Resources.id`; string, required) — Unique identifier for the Group, assigned by Cloudflare. System groups are prefixed `cloudflare-v1-<permissionGroupTag>`; custom groups use a UUID-style tag.
    - example: `"cloudflare-v1-023e105f4ecef8ad9ca31a8372d0c353"`
  - `schemas` (`scim-groups-list.response.200.Resources.schemas`; array of string, required) — Must contain `urn:ietf:params:scim:schemas:core:2.0:Group`.
    - example: `["urn:ietf:params:scim:schemas:core:2.0:Group"]`
  - `externalId` (`scim-groups-list.response.200.Resources.externalId`; string, optional) — Identifier for the Group as defined by the provisioning client (IdP).
    - example: `"idp-group-456"`
  - `meta` (`scim-groups-list.response.200.Resources.meta`; object, optional) — Resource metadata for a SCIM Group.
    - `resourceType` (`scim-groups-list.response.200.Resources.meta.resourceType`; string, optional) — The name of the resource type.
      - example: `"Group"`
- `schemas` (`scim-groups-list.response.200.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:ListResponse"]`
- `totalResults` (`scim-groups-list.response.200.totalResults`; integer, required) — The total number of results matching the query.
  - example: `5`
- `itemsPerPage` (`scim-groups-list.response.200.itemsPerPage`; integer, optional) — The number of resources returned in this page.
  - example: `5`
- `startIndex` (`scim-groups-list.response.200.startIndex`; integer, optional) — The 1-based index of the first result in this set.
  - example: `1`

### 4XX

List SCIM Groups response failure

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

- `schemas` (`scim-groups-list.response.4XX.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:Error"]`
- `status` (`scim-groups-list.response.4XX.status`; string, required) — The HTTP status code as a string.
  - example: `"400"`
- `detail` (`scim-groups-list.response.4XX.detail`; string, optional) — A human-readable message describing the error.
  - example: `"Invalid SCIM request: userName is required"`
- `scimType` (`scim-groups-list.response.4XX.scimType`; string, optional) — A SCIM detail error keyword (RFC 7644 Section 3.12). Only present for specific error conditions (e.g. `uniqueness` for duplicate member).
  - example: `"uniqueness"`


Source: https://docs.cf-api-docs.workers.dev/api/scim/groups/methods/list/index.md
