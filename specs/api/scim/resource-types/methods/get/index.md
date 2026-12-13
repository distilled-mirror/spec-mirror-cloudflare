---
title: "Get SCIM Resource Type"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get SCIM Resource Type

Path: API Reference › SCIM › Resource Types

`GET /accounts/{account_id}/scim/v2/ResourceTypes/{resource_type_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/scim/v2/ResourceTypes/{resource_type_id}`

Returns a single SCIM resource type by ID (RFC 7643 Section 6). Valid IDs are `User` and `Group`.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`, `Account Settings Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`scim-resource-types-get.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `resource_type_id` (`scim-resource-types-get.path.resource_type_id`; string, required) — The resource type identifier.
  - one of `"User"`, `"Group"` · example: `"User"`

## Code samples

### cf CLI

```cf
cf scim resource-types get <resource-type-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/scim/v2/ResourceTypes/$RESOURCE_TYPE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get SCIM Resource Type response

#### Example

```json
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
```

- `endpoint` (`scim-resource-types-get.response.200.endpoint`; string, required) — The resource type's HTTP-addressable endpoint relative to the base URL.
  - example: `"/Users"`
- `id` (`scim-resource-types-get.response.200.id`; string, required) — The resource type's server unique id.
  - example: `"User"`
- `name` (`scim-resource-types-get.response.200.name`; string, required) — The resource type name.
  - example: `"User"`
- `schema` (`scim-resource-types-get.response.200.schema`; string, required) — The resource type's primary/base schema URI.
  - example: `"urn:ietf:params:scim:schemas:core:2.0:User"`
- `schemas` (`scim-resource-types-get.response.200.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:schemas:core:2.0:ResourceType"]`
- `description` (`scim-resource-types-get.response.200.description`; string, optional) — The resource type's human-readable description.
  - example: `"User Account"`
- `meta` (`scim-resource-types-get.response.200.meta`; object, optional) — Metadata for a SCIM ResourceType resource.
  - `location` (`scim-resource-types-get.response.200.meta.location`; string, optional) — The URI of the resource being returned.
    - example: `"https://api.cloudflare.com/accounts/023e105f4ecef8ad9ca31a8372d0c353/scim/v2/ResourceTypes/User"`
  - `resourceType` (`scim-resource-types-get.response.200.meta.resourceType`; string, optional) — The name of the resource type of the resource.
    - example: `"ResourceType"`
- `schemaExtensions` (`scim-resource-types-get.response.200.schemaExtensions`; array of object, optional) — A list of URIs of the resource type's schema extensions.
  - `required` (`scim-resource-types-get.response.200.schemaExtensions.required`; boolean, required) — Whether the extension is required.
  - `schema` (`scim-resource-types-get.response.200.schemaExtensions.schema`; string, required) — The URI of the extension schema.

### 4XX

Get SCIM Resource Type response failure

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

- `schemas` (`scim-resource-types-get.response.4XX.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:Error"]`
- `status` (`scim-resource-types-get.response.4XX.status`; string, required) — The HTTP status code as a string.
  - example: `"400"`
- `detail` (`scim-resource-types-get.response.4XX.detail`; string, optional) — A human-readable message describing the error.
  - example: `"Invalid SCIM request: userName is required"`
- `scimType` (`scim-resource-types-get.response.4XX.scimType`; string, optional) — A SCIM detail error keyword (RFC 7644 Section 3.12). Only present for specific error conditions (e.g. `uniqueness` for duplicate member).
  - example: `"uniqueness"`


Source: https://docs.cf-api-docs.workers.dev/api/scim/resource-types/methods/get/index.md
