---
title: "List SCIM Users"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List SCIM Users

Path: API Reference › SCIM › Users

`GET /accounts/{account_id}/scim/v2/Users`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/scim/v2/Users`

Lists account members as SCIM User resources. Supports optional filtering by `userName` (email) using the SCIM filter syntax (e.g. `userName eq "user@example.com"`). Pagination is controlled via `startIndex` and `count` query parameters per RFC 7644 Section 3.4.2.4.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`, `Account Settings Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`scim-users-list.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Query parameters

- `startIndex` (`scim-users-list.query.startIndex`; integer, optional) — The 1-based index of the first result in the current set of list results. Values less than 1 are treated as 1.
  - minimum: `1` · default: `1`
- `count` (`scim-users-list.query.count`; integer, optional) — Specifies the desired maximum number of query results per page.
  - minimum: `0`
- `filter` (`scim-users-list.query.filter`; string, optional) — SCIM filter expression (RFC 7644 Section 3.4.2.2). Only `userName eq "value"` is supported.
  - example: `"userName eq \"user@example.com\""`

## Code samples

### cf CLI

```cf
cf scim users list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/scim/v2/Users \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List SCIM Users response

#### Example

```json
{
  "Resources": [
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
  ],
  "itemsPerPage": 3,
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:ListResponse"
  ],
  "startIndex": 1,
  "totalResults": 3
}
```

- `Resources` (`scim-users-list.response.200.Resources`; array of object, required)
  - `active` (`scim-users-list.response.200.Resources.active`; boolean, required) — A Boolean value indicating the user's administrative status. Set to `false` to deprovision the user, removing their membership from the account.
    - example: `true`
  - `id` (`scim-users-list.response.200.Resources.id`; string, required) — Unique identifier for the user, assigned by Cloudflare (user tag).
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `schemas` (`scim-users-list.response.200.Resources.schemas`; array of string, required) — Must contain `urn:ietf:params:scim:schemas:core:2.0:User`.
    - example: `["urn:ietf:params:scim:schemas:core:2.0:User"]`
  - `userName` (`scim-users-list.response.200.Resources.userName`; string, required) — Unique identifier for the user, equal to the user's email address.
    - format: `email` · example: `"user@example.com"`
  - `displayName` (`scim-users-list.response.200.Resources.displayName`; string, optional) — The display name shown for the user. Falls back to formatted name or userName if not set.
    - example: `"Jane Smith"`
  - `emails` (`scim-users-list.response.200.Resources.emails`; array of object, optional) — Always contains a single primary work email matching `userName`.
    - `value` (`scim-users-list.response.200.Resources.emails.value`; string, required) — The email address value.
      - format: `email` · example: `"user@example.com"`
    - `primary` (`scim-users-list.response.200.Resources.emails.primary`; boolean, optional) — A Boolean value indicating the preferred email address.
      - example: `true`
    - `type` (`scim-users-list.response.200.Resources.emails.type`; string, optional) — A label indicating the attribute's function, e.g., "work" or "home".
      - example: `"work"`
  - `externalId` (`scim-users-list.response.200.Resources.externalId`; string, optional) — An identifier for the user as defined by the provisioning client (IdP). This value is stored and returned but not interpreted by Cloudflare.
    - example: `"idp-user-abc123"`
  - `groups` (`scim-users-list.response.200.Resources.groups`; array of string, optional) — A list of group identifiers to which the user belongs. Includes both system group tags (prefixed `cloudflare-v1-`) and custom user group tags.
    - example: `["cloudflare-v1-023e105f4ecef8ad9ca31a8372d0c353"]`
  - `meta` (`scim-users-list.response.200.Resources.meta`; object, optional) — Resource metadata for a SCIM User.
    - `resourceType` (`scim-users-list.response.200.Resources.meta.resourceType`; string, optional) — The name of the resource type.
      - example: `"User"`
  - `name` (`scim-users-list.response.200.Resources.name`; object, optional) — The components of the user's real name.
    - `familyName` (`scim-users-list.response.200.Resources.name.familyName`; string, optional) — The family name (last name) of the user.
      - example: `"Smith"`
    - `formatted` (`scim-users-list.response.200.Resources.name.formatted`; string, optional) — The full name, including all middle names, titles, and suffixes as appropriate, formatted for display.
      - example: `"Jane Smith"`
    - `givenName` (`scim-users-list.response.200.Resources.name.givenName`; string, optional) — The given name (first name) of the user.
      - example: `"Jane"`
- `schemas` (`scim-users-list.response.200.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:ListResponse"]`
- `totalResults` (`scim-users-list.response.200.totalResults`; integer, required) — The total number of results matching the query.
  - example: `3`
- `itemsPerPage` (`scim-users-list.response.200.itemsPerPage`; integer, optional) — The number of resources returned in this page.
  - example: `3`
- `startIndex` (`scim-users-list.response.200.startIndex`; integer, optional) — The 1-based index of the first result in this set.
  - example: `1`

### 4XX

List SCIM Users response failure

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

- `schemas` (`scim-users-list.response.4XX.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:Error"]`
- `status` (`scim-users-list.response.4XX.status`; string, required) — The HTTP status code as a string.
  - example: `"400"`
- `detail` (`scim-users-list.response.4XX.detail`; string, optional) — A human-readable message describing the error.
  - example: `"Invalid SCIM request: userName is required"`
- `scimType` (`scim-users-list.response.4XX.scimType`; string, optional) — A SCIM detail error keyword (RFC 7644 Section 3.12). Only present for specific error conditions (e.g. `uniqueness` for duplicate member).
  - example: `"uniqueness"`


Source: https://docs.cf-api-docs.workers.dev/api/scim/users/methods/list/index.md
