---
title: "List SCIM Resource Types"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List SCIM Resource Types

Path: API Reference › SCIM › Resource Types

`GET /accounts/{account_id}/scim/v2/ResourceTypes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/scim/v2/ResourceTypes`

Returns the list of SCIM resource types supported by the Cloudflare SCIM service (RFC 7643 Section 6, RFC 7644 Section 4). Clients use this to discover available resource categories (e.g. Users, Groups) and their associated schemas. Query parameters are not supported on this endpoint.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`, `Account Settings Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`scim-resource-types-list.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Code samples

### cf CLI

```cf
cf scim resource-types list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/scim/v2/ResourceTypes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List SCIM Resource Types response

#### Example

```json
{
  "Resources": [
    {
      "description": "User Account",
      "endpoint": "/Users",
      "id": "User",
      "meta": {
        "location": "https://api.cloudflare.com/accounts/023e105f4ecef8ad9ca31a8372d0c353/scim/v2/ResourceTypes/User",
        "resourceType": "ResourceType"
      },
      "name": "User",
      "schema": "urn:ietf:params:scim:schemas:core:2.0:User",
      "schemaExtensions": [
        {
          "required": true,
          "schema": "string"
        }
      ],
      "schemas": [
        "urn:ietf:params:scim:schemas:core:2.0:ResourceType"
      ]
    }
  ],
  "itemsPerPage": 2,
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:ListResponse"
  ],
  "startIndex": 1,
  "totalResults": 2
}
```

- `Resources` (`scim-resource-types-list.response.200.Resources`; array of object, required)
  - `endpoint` (`scim-resource-types-list.response.200.Resources.endpoint`; string, required) — The resource type's HTTP-addressable endpoint relative to the base URL.
    - example: `"/Users"`
  - `id` (`scim-resource-types-list.response.200.Resources.id`; string, required) — The resource type's server unique id.
    - example: `"User"`
  - `name` (`scim-resource-types-list.response.200.Resources.name`; string, required) — The resource type name.
    - example: `"User"`
  - `schema` (`scim-resource-types-list.response.200.Resources.schema`; string, required) — The resource type's primary/base schema URI.
    - example: `"urn:ietf:params:scim:schemas:core:2.0:User"`
  - `schemas` (`scim-resource-types-list.response.200.Resources.schemas`; array of string, required)
    - example: `["urn:ietf:params:scim:schemas:core:2.0:ResourceType"]`
  - `description` (`scim-resource-types-list.response.200.Resources.description`; string, optional) — The resource type's human-readable description.
    - example: `"User Account"`
  - `meta` (`scim-resource-types-list.response.200.Resources.meta`; object, optional) — Metadata for a SCIM ResourceType resource.
    - `location` (`scim-resource-types-list.response.200.Resources.meta.location`; string, optional) — The URI of the resource being returned.
      - example: `"https://api.cloudflare.com/accounts/023e105f4ecef8ad9ca31a8372d0c353/scim/v2/ResourceTypes/User"`
    - `resourceType` (`scim-resource-types-list.response.200.Resources.meta.resourceType`; string, optional) — The name of the resource type of the resource.
      - example: `"ResourceType"`
  - `schemaExtensions` (`scim-resource-types-list.response.200.Resources.schemaExtensions`; array of object, optional) — A list of URIs of the resource type's schema extensions.
    - `required` (`scim-resource-types-list.response.200.Resources.schemaExtensions.required`; boolean, required) — Whether the extension is required.
    - `schema` (`scim-resource-types-list.response.200.Resources.schemaExtensions.schema`; string, required) — The URI of the extension schema.
- `schemas` (`scim-resource-types-list.response.200.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:ListResponse"]`
- `totalResults` (`scim-resource-types-list.response.200.totalResults`; integer, required)
  - example: `2`
- `itemsPerPage` (`scim-resource-types-list.response.200.itemsPerPage`; integer, optional)
  - example: `2`
- `startIndex` (`scim-resource-types-list.response.200.startIndex`; integer, optional)
  - example: `1`

### 4XX

List SCIM Resource Types response failure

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

- `schemas` (`scim-resource-types-list.response.4XX.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:Error"]`
- `status` (`scim-resource-types-list.response.4XX.status`; string, required) — The HTTP status code as a string.
  - example: `"400"`
- `detail` (`scim-resource-types-list.response.4XX.detail`; string, optional) — A human-readable message describing the error.
  - example: `"Invalid SCIM request: userName is required"`
- `scimType` (`scim-resource-types-list.response.4XX.scimType`; string, optional) — A SCIM detail error keyword (RFC 7644 Section 3.12). Only present for specific error conditions (e.g. `uniqueness` for duplicate member).
  - example: `"uniqueness"`


Source: https://docs.cf-api-docs.workers.dev/api/scim/resource-types/methods/list/index.md
