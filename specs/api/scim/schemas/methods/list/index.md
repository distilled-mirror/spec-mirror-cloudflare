---
title: "List SCIM Schemas"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List SCIM Schemas

Path: API Reference › SCIM › Schemas

`GET /accounts/{account_id}/scim/v2/Schemas`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/scim/v2/Schemas`

Returns the list of SCIM schemas supported by the Cloudflare SCIM service (RFC 7643 Section 7, RFC 7644 Section 4). Clients use this to introspect the attributes of each resource type. Query parameters are not supported on this endpoint.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`, `Account Settings Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`scim-schemas-list.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Code samples

### cf CLI

```cf
cf scim schemas list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/scim/v2/Schemas \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List SCIM Schemas response

#### Example

```json
{
  "Resources": [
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
                null
              ],
              "caseExact": false,
              "description": "string",
              "multiValued": false,
              "mutability": "readWrite",
              "name": "userName",
              "referenceTypes": [
                null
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
  ],
  "itemsPerPage": 2,
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:ListResponse"
  ],
  "startIndex": 1,
  "totalResults": 2
}
```

- `Resources` (`scim-schemas-list.response.200.Resources`; array of object, required)
  - `attributes` (`scim-schemas-list.response.200.Resources.attributes`; array of object, required) — A complex attribute that includes the attributes of a schema.
    - `caseExact` (`scim-schemas-list.response.200.Resources.attributes.caseExact`; boolean, required) — Indicates if the string attribute is case-sensitive.
      - example: `false`
    - `description` (`scim-schemas-list.response.200.Resources.attributes.description`; string, required) — A human-readable description of the attribute.
    - `multiValued` (`scim-schemas-list.response.200.Resources.attributes.multiValued`; boolean, required) — Indicates if the attribute is multi-valued.
      - example: `false`
    - `mutability` (`scim-schemas-list.response.200.Resources.attributes.mutability`; string, required) — Indicates the circumstances under which the value of the attribute can be defined or redefined.
      - one of `"readOnly"`, `"readWrite"`, `"immutable"`, `"writeOnly"` · example: `"readWrite"`
    - `name` (`scim-schemas-list.response.200.Resources.attributes.name`; string, required) — The attribute's name.
      - example: `"userName"`
    - `required` (`scim-schemas-list.response.200.Resources.attributes.required`; boolean, required) — Indicates if the attribute is required.
      - example: `false`
    - `returned` (`scim-schemas-list.response.200.Resources.attributes.returned`; string, required) — Indicates when an attribute and associated values are returned in response to a GET request or in response to a PUT, POST, or PATCH request.
      - one of `"always"`, `"never"`, `"default"`, `"request"` · example: `"default"`
    - `type` (`scim-schemas-list.response.200.Resources.attributes.type`; string, required) — The attribute's data type.
      - one of `"string"`, `"boolean"`, `"decimal"`, `"integer"`, `"dateTime"`, `"reference"`, `"complex"` · example: `"string"`
    - `uniqueness` (`scim-schemas-list.response.200.Resources.attributes.uniqueness`; string, required) — Indicates how the service provider enforces uniqueness of attribute values.
      - one of `"none"`, `"server"`, `"global"` · example: `"none"`
    - `canonicalValues` (`scim-schemas-list.response.200.Resources.attributes.canonicalValues`; array of string, optional) — A collection of canonical values for the attribute.
    - `referenceTypes` (`scim-schemas-list.response.200.Resources.attributes.referenceTypes`; array of string, optional) — A multi-valued attribute that indicates the SCIM resource types that may be referenced.
    - `subAttributes` (`scim-schemas-list.response.200.Resources.attributes.subAttributes`; array of object, optional) — Defines a set of sub-attributes when the attribute type is `complex`.
      - `caseExact` (`scim-schemas-list.response.200.Resources.attributes.subAttributes.caseExact`; boolean, required) — Indicates if the string attribute is case-sensitive.
        - example: `false`
      - `description` (`scim-schemas-list.response.200.Resources.attributes.subAttributes.description`; string, required) — A human-readable description of the attribute.
      - `multiValued` (`scim-schemas-list.response.200.Resources.attributes.subAttributes.multiValued`; boolean, required) — Indicates if the attribute is multi-valued.
        - example: `false`
      - `mutability` (`scim-schemas-list.response.200.Resources.attributes.subAttributes.mutability`; string, required) — Indicates the circumstances under which the value of the attribute can be defined or redefined.
        - one of `"readOnly"`, `"readWrite"`, `"immutable"`, `"writeOnly"` · example: `"readWrite"`
      - `name` (`scim-schemas-list.response.200.Resources.attributes.subAttributes.name`; string, required) — The attribute's name.
        - example: `"userName"`
      - `required` (`scim-schemas-list.response.200.Resources.attributes.subAttributes.required`; boolean, required) — Indicates if the attribute is required.
        - example: `false`
      - `returned` (`scim-schemas-list.response.200.Resources.attributes.subAttributes.returned`; string, required) — Indicates when an attribute and associated values are returned in response to a GET request or in response to a PUT, POST, or PATCH request.
        - one of `"always"`, `"never"`, `"default"`, `"request"` · example: `"default"`
      - `type` (`scim-schemas-list.response.200.Resources.attributes.subAttributes.type`; string, required) — The attribute's data type.
        - one of `"string"`, `"boolean"`, `"decimal"`, `"integer"`, `"dateTime"`, `"reference"`, `"complex"` · example: `"string"`
      - `uniqueness` (`scim-schemas-list.response.200.Resources.attributes.subAttributes.uniqueness`; string, required) — Indicates how the service provider enforces uniqueness of attribute values.
        - one of `"none"`, `"server"`, `"global"` · example: `"none"`
      - `canonicalValues` (`scim-schemas-list.response.200.Resources.attributes.subAttributes.canonicalValues`; array of string, optional) — A collection of canonical values for the attribute.
      - `referenceTypes` (`scim-schemas-list.response.200.Resources.attributes.subAttributes.referenceTypes`; array of string, optional) — A multi-valued attribute that indicates the SCIM resource types that may be referenced.
      - `subAttributes` (`scim-schemas-list.response.200.Resources.attributes.subAttributes.subAttributes`; array of iam\_scim\_schema\_attr, optional) — Defines a set of sub-attributes when the attribute type is `complex`.
  - `id` (`scim-schemas-list.response.200.Resources.id`; string, required) — The unique URI of the schema.
    - example: `"urn:ietf:params:scim:schemas:core:2.0:User"`
  - `name` (`scim-schemas-list.response.200.Resources.name`; string, required) — The schema's human-readable name.
    - example: `"User"`
  - `schemas` (`scim-schemas-list.response.200.Resources.schemas`; array of string, required)
    - example: `["urn:ietf:params:scim:schemas:core:2.0:Schema"]`
  - `description` (`scim-schemas-list.response.200.Resources.description`; string, optional) — The schema's human-readable description.
    - example: `"User Account"`
  - `meta` (`scim-schemas-list.response.200.Resources.meta`; object, optional) — Metadata for a SCIM Schema resource.
    - `location` (`scim-schemas-list.response.200.Resources.meta.location`; string, optional) — The URI of the resource being returned.
      - example: `"https://api.cloudflare.com/accounts/023e105f4ecef8ad9ca31a8372d0c353/scim/v2/Schemas/urn:ietf:params:scim:schemas:core:2.0:User"`
    - `resourceType` (`scim-schemas-list.response.200.Resources.meta.resourceType`; string, optional) — The name of the resource type of the resource.
      - example: `"Schema"`
- `schemas` (`scim-schemas-list.response.200.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:ListResponse"]`
- `totalResults` (`scim-schemas-list.response.200.totalResults`; integer, required)
  - example: `2`
- `itemsPerPage` (`scim-schemas-list.response.200.itemsPerPage`; integer, optional)
  - example: `2`
- `startIndex` (`scim-schemas-list.response.200.startIndex`; integer, optional)
  - example: `1`

### 4XX

List SCIM Schemas response failure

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

- `schemas` (`scim-schemas-list.response.4XX.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:Error"]`
- `status` (`scim-schemas-list.response.4XX.status`; string, required) — The HTTP status code as a string.
  - example: `"400"`
- `detail` (`scim-schemas-list.response.4XX.detail`; string, optional) — A human-readable message describing the error.
  - example: `"Invalid SCIM request: userName is required"`
- `scimType` (`scim-schemas-list.response.4XX.scimType`; string, optional) — A SCIM detail error keyword (RFC 7644 Section 3.12). Only present for specific error conditions (e.g. `uniqueness` for duplicate member).
  - example: `"uniqueness"`


Source: https://docs.cf-api-docs.workers.dev/api/scim/schemas/methods/list/index.md
