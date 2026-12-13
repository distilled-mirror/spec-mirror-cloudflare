---
title: "Get SCIM Schema"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get SCIM Schema

Path: API Reference › SCIM › Schemas

`GET /accounts/{account_id}/scim/v2/Schemas/{schema_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/scim/v2/Schemas/{schema_id}`

Returns a single SCIM schema definition by schema URI ID (RFC 7643 Section 7). Valid IDs are `urn:ietf:params:scim:schemas:core:2.0:User` and `urn:ietf:params:scim:schemas:core:2.0:Group`.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`, `Account Settings Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`scim-schemas-get.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `schema_id` (`scim-schemas-get.path.schema_id`; string, required) — The schema URI identifier.
  - example: `"urn:ietf:params:scim:schemas:core:2.0:User"`

## Code samples

### cf CLI

```cf
cf scim schemas get <schema-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/scim/v2/Schemas/$SCHEMA_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get SCIM Schema response

#### Example

```json
{
  "attributes": [
    {
      "canonicalValues": [
        "string"
      ],
      "caseExact": false,
      "description": "string",
      "multiValued": false,
      "mutability": "readWrite",
      "name": "userName",
      "referenceTypes": [
        "string"
      ],
      "required": false,
      "returned": "default",
      "subAttributes": [
        {
          "canonicalValues": [
            "string"
          ],
          "caseExact": false,
          "description": "string",
          "multiValued": false,
          "mutability": "readWrite",
          "name": "userName",
          "referenceTypes": [
            "string"
          ],
          "required": false,
          "returned": "default",
          "subAttributes": [],
          "type": "string",
          "uniqueness": "none"
        }
      ],
      "type": "string",
      "uniqueness": "none"
    }
  ],
  "description": "User Account",
  "id": "urn:ietf:params:scim:schemas:core:2.0:User",
  "meta": {
    "location": "https://api.cloudflare.com/accounts/023e105f4ecef8ad9ca31a8372d0c353/scim/v2/Schemas/urn:ietf:params:scim:schemas:core:2.0:User",
    "resourceType": "Schema"
  },
  "name": "User",
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:Schema"
  ]
}
```

- `attributes` (`scim-schemas-get.response.200.attributes`; array of object, required) — A complex attribute that includes the attributes of a schema.
  - `caseExact` (`scim-schemas-get.response.200.attributes.caseExact`; boolean, required) — Indicates if the string attribute is case-sensitive.
    - example: `false`
  - `description` (`scim-schemas-get.response.200.attributes.description`; string, required) — A human-readable description of the attribute.
  - `multiValued` (`scim-schemas-get.response.200.attributes.multiValued`; boolean, required) — Indicates if the attribute is multi-valued.
    - example: `false`
  - `mutability` (`scim-schemas-get.response.200.attributes.mutability`; string, required) — Indicates the circumstances under which the value of the attribute can be defined or redefined.
    - one of `"readOnly"`, `"readWrite"`, `"immutable"`, `"writeOnly"` · example: `"readWrite"`
  - `name` (`scim-schemas-get.response.200.attributes.name`; string, required) — The attribute's name.
    - example: `"userName"`
  - `required` (`scim-schemas-get.response.200.attributes.required`; boolean, required) — Indicates if the attribute is required.
    - example: `false`
  - `returned` (`scim-schemas-get.response.200.attributes.returned`; string, required) — Indicates when an attribute and associated values are returned in response to a GET request or in response to a PUT, POST, or PATCH request.
    - one of `"always"`, `"never"`, `"default"`, `"request"` · example: `"default"`
  - `type` (`scim-schemas-get.response.200.attributes.type`; string, required) — The attribute's data type.
    - one of `"string"`, `"boolean"`, `"decimal"`, `"integer"`, `"dateTime"`, `"reference"`, `"complex"` · example: `"string"`
  - `uniqueness` (`scim-schemas-get.response.200.attributes.uniqueness`; string, required) — Indicates how the service provider enforces uniqueness of attribute values.
    - one of `"none"`, `"server"`, `"global"` · example: `"none"`
  - `canonicalValues` (`scim-schemas-get.response.200.attributes.canonicalValues`; array of string, optional) — A collection of canonical values for the attribute.
  - `referenceTypes` (`scim-schemas-get.response.200.attributes.referenceTypes`; array of string, optional) — A multi-valued attribute that indicates the SCIM resource types that may be referenced.
  - `subAttributes` (`scim-schemas-get.response.200.attributes.subAttributes`; array of object, optional) — Defines a set of sub-attributes when the attribute type is `complex`.
    - `caseExact` (`scim-schemas-get.response.200.attributes.subAttributes.caseExact`; boolean, required) — Indicates if the string attribute is case-sensitive.
      - example: `false`
    - `description` (`scim-schemas-get.response.200.attributes.subAttributes.description`; string, required) — A human-readable description of the attribute.
    - `multiValued` (`scim-schemas-get.response.200.attributes.subAttributes.multiValued`; boolean, required) — Indicates if the attribute is multi-valued.
      - example: `false`
    - `mutability` (`scim-schemas-get.response.200.attributes.subAttributes.mutability`; string, required) — Indicates the circumstances under which the value of the attribute can be defined or redefined.
      - one of `"readOnly"`, `"readWrite"`, `"immutable"`, `"writeOnly"` · example: `"readWrite"`
    - `name` (`scim-schemas-get.response.200.attributes.subAttributes.name`; string, required) — The attribute's name.
      - example: `"userName"`
    - `required` (`scim-schemas-get.response.200.attributes.subAttributes.required`; boolean, required) — Indicates if the attribute is required.
      - example: `false`
    - `returned` (`scim-schemas-get.response.200.attributes.subAttributes.returned`; string, required) — Indicates when an attribute and associated values are returned in response to a GET request or in response to a PUT, POST, or PATCH request.
      - one of `"always"`, `"never"`, `"default"`, `"request"` · example: `"default"`
    - `type` (`scim-schemas-get.response.200.attributes.subAttributes.type`; string, required) — The attribute's data type.
      - one of `"string"`, `"boolean"`, `"decimal"`, `"integer"`, `"dateTime"`, `"reference"`, `"complex"` · example: `"string"`
    - `uniqueness` (`scim-schemas-get.response.200.attributes.subAttributes.uniqueness`; string, required) — Indicates how the service provider enforces uniqueness of attribute values.
      - one of `"none"`, `"server"`, `"global"` · example: `"none"`
    - `canonicalValues` (`scim-schemas-get.response.200.attributes.subAttributes.canonicalValues`; array of string, optional) — A collection of canonical values for the attribute.
    - `referenceTypes` (`scim-schemas-get.response.200.attributes.subAttributes.referenceTypes`; array of string, optional) — A multi-valued attribute that indicates the SCIM resource types that may be referenced.
    - `subAttributes` (`scim-schemas-get.response.200.attributes.subAttributes.subAttributes`; array of iam\_scim\_schema\_attr, optional) — Defines a set of sub-attributes when the attribute type is `complex`.
- `id` (`scim-schemas-get.response.200.id`; string, required) — The unique URI of the schema.
  - example: `"urn:ietf:params:scim:schemas:core:2.0:User"`
- `name` (`scim-schemas-get.response.200.name`; string, required) — The schema's human-readable name.
  - example: `"User"`
- `schemas` (`scim-schemas-get.response.200.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:schemas:core:2.0:Schema"]`
- `description` (`scim-schemas-get.response.200.description`; string, optional) — The schema's human-readable description.
  - example: `"User Account"`
- `meta` (`scim-schemas-get.response.200.meta`; object, optional) — Metadata for a SCIM Schema resource.
  - `location` (`scim-schemas-get.response.200.meta.location`; string, optional) — The URI of the resource being returned.
    - example: `"https://api.cloudflare.com/accounts/023e105f4ecef8ad9ca31a8372d0c353/scim/v2/Schemas/urn:ietf:params:scim:schemas:core:2.0:User"`
  - `resourceType` (`scim-schemas-get.response.200.meta.resourceType`; string, optional) — The name of the resource type of the resource.
    - example: `"Schema"`

### 4XX

Get SCIM Schema response failure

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

- `schemas` (`scim-schemas-get.response.4XX.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:Error"]`
- `status` (`scim-schemas-get.response.4XX.status`; string, required) — The HTTP status code as a string.
  - example: `"400"`
- `detail` (`scim-schemas-get.response.4XX.detail`; string, optional) — A human-readable message describing the error.
  - example: `"Invalid SCIM request: userName is required"`
- `scimType` (`scim-schemas-get.response.4XX.scimType`; string, optional) — A SCIM detail error keyword (RFC 7644 Section 3.12). Only present for specific error conditions (e.g. `uniqueness` for duplicate member).
  - example: `"uniqueness"`


Source: https://docs.cf-api-docs.workers.dev/api/scim/schemas/methods/get/index.md
