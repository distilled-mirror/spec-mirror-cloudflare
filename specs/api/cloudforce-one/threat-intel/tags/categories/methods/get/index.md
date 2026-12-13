---
title: "Get a tag category"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a tag category

Path: API Reference › Cloudforce One › Threat Intel › Tags › Categories

`GET /accounts/{account_id}/cloudforce-one/events/tag-categories/{category_uuid}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tag-categories/{category_uuid}`

Returns a tag category by its UUID, including the custom fields defined in its `schema`.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TagCategoryDetail.path.account_id`; string, required) — Account ID.
- `category_uuid` (`get_TagCategoryDetail.path.category_uuid`; string, required) — Tag Category UUID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags categories get <category-uuid>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tag-categories/$CATEGORY_UUID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the tag category.

#### Example

```json
{
  "createdAt": "string",
  "description": "string",
  "name": "Actor",
  "schema": [
    {
      "allowedValues": [
        "low",
        "medium",
        "high",
        "critical"
      ],
      "annotations": {
        "confidence": true,
        "tlp": true
      },
      "deprecated": true,
      "deprecatedValues": [
        "string"
      ],
      "element": {
        "allowedValues": [
          "low",
          "medium",
          "high",
          "critical"
        ],
        "annotations": {
          "confidence": true,
          "tlp": true
        },
        "deprecated": true,
        "deprecatedValues": [
          "string"
        ],
        "element": {
          "allowedValues": [
            "low",
            "medium",
            "high",
            "critical"
          ],
          "annotations": {
            "confidence": true,
            "tlp": true
          },
          "deprecated": true,
          "deprecatedValues": [
            "string"
          ],
          "element": {
            "allowedValues": [
              "low",
              "medium",
              "high",
              "critical"
            ],
            "annotations": {
              "confidence": true,
              "tlp": true
            },
            "deprecated": true,
            "deprecatedValues": [
              "string"
            ],
            "element": {
              "allowedValues": [
                "low",
                "medium",
                "high",
                "critical"
              ],
              "annotations": {},
              "deprecated": true,
              "deprecatedValues": [
                null
              ],
              "element": {
                "allowedValues": [],
                "annotations": {},
                "deprecatedValues": [],
                "element": {},
                "numberConstraint": {},
                "properties": {}
              },
              "enforcement": "error",
              "format": "date",
              "key": "family",
              "kind": "string",
              "label": "Attacker Name",
              "maxLength": 0,
              "numberConstraint": {},
              "properties": {
                "property1": {},
                "property2": {}
              },
              "required": true
            },
            "enforcement": "error",
            "format": "date",
            "key": "family",
            "kind": "string",
            "label": "Attacker Name",
            "maxLength": 0,
            "numberConstraint": {
              "integer": true,
              "max": 0,
              "min": 0
            },
            "properties": {
              "property1": {
                "allowedValues": [],
                "annotations": {},
                "deprecatedValues": [],
                "element": {},
                "numberConstraint": {},
                "properties": {}
              },
              "property2": {
                "allowedValues": [],
                "annotations": {},
                "deprecatedValues": [],
                "element": {},
                "numberConstraint": {},
                "properties": {}
              }
            },
            "required": true
          },
          "enforcement": "error",
          "format": "date",
          "key": "family",
          "kind": "string",
          "label": "Attacker Name",
          "maxLength": 0,
          "numberConstraint": {
            "integer": true,
            "max": 0,
            "min": 0
          },
          "properties": {
            "property1": {
              "allowedValues": [
                "low",
                "medium",
                "high",
                "critical"
              ],
              "annotations": {},
              "deprecated": true,
              "deprecatedValues": [
                null
              ],
              "element": {
                "allowedValues": [],
                "annotations": {},
                "deprecatedValues": [],
                "element": {},
                "numberConstraint": {},
                "properties": {}
              },
              "enforcement": "error",
              "format": "date",
              "key": "family",
              "kind": "string",
              "label": "Attacker Name",
              "maxLength": 0,
              "numberConstraint": {},
              "properties": {},
              "required": true
            },
            "property2": {
              "allowedValues": [
                "low",
                "medium",
                "high",
                "critical"
              ],
              "annotations": {},
              "deprecated": true,
              "deprecatedValues": [
                null
              ],
              "element": {
                "allowedValues": [],
                "annotations": {},
                "deprecatedValues": [],
                "element": {},
                "numberConstraint": {},
                "properties": {}
              },
              "enforcement": "error",
              "format": "date",
              "key": "family",
              "kind": "string",
              "label": "Attacker Name",
              "maxLength": 0,
              "numberConstraint": {},
              "properties": {},
              "required": true
            }
          },
          "required": true
        },
        "enforcement": "error",
        "format": "date",
        "key": "family",
        "kind": "string",
        "label": "Attacker Name",
        "maxLength": 0,
        "numberConstraint": {
          "integer": true,
          "max": 0,
          "min": 0
        },
        "properties": {
          "property1": {
            "allowedValues": [
              "low",
              "medium",
              "high",
              "critical"
            ],
            "annotations": {
              "confidence": true,
              "tlp": true
            },
            "deprecated": true,
            "deprecatedValues": [
              "string"
            ],
            "element": {
              "allowedValues": [
                "low",
                "medium",
                "high",
                "critical"
              ],
              "annotations": {},
              "deprecated": true,
              "deprecatedValues": [
                null
              ],
              "element": {
                "allowedValues": [],
                "annotations": {},
                "deprecatedValues": [],
                "element": {},
                "numberConstraint": {},
                "properties": {}
              },
              "enforcement": "error",
              "format": "date",
              "key": "family",
              "kind": "string",
              "label": "Attacker Name",
              "maxLength": 0,
              "numberConstraint": {},
              "properties": {},
              "required": true
            },
            "enforcement": "error",
            "format": "date",
            "key": "family",
            "kind": "string",
            "label": "Attacker Name",
            "maxLength": 0,
            "numberConstraint": {
              "integer": true,
              "max": 0,
              "min": 0
            },
            "properties": {},
            "required": true
          },
          "property2": {
            "allowedValues": [
              "low",
              "medium",
              "high",
              "critical"
            ],
            "annotations": {
              "confidence": true,
              "tlp": true
            },
            "deprecated": true,
            "deprecatedValues": [
              "string"
            ],
            "element": {
              "allowedValues": [
                "low",
                "medium",
                "high",
                "critical"
              ],
              "annotations": {},
              "deprecated": true,
              "deprecatedValues": [
                null
              ],
              "element": {
                "allowedValues": [],
                "annotations": {},
                "deprecatedValues": [],
                "element": {},
                "numberConstraint": {},
                "properties": {}
              },
              "enforcement": "error",
              "format": "date",
              "key": "family",
              "kind": "string",
              "label": "Attacker Name",
              "maxLength": 0,
              "numberConstraint": {},
              "properties": {},
              "required": true
            },
            "enforcement": "error",
            "format": "date",
            "key": "family",
            "kind": "string",
            "label": "Attacker Name",
            "maxLength": 0,
            "numberConstraint": {
              "integer": true,
              "max": 0,
              "min": 0
            },
            "properties": {},
            "required": true
          }
        },
        "required": true
      },
      "enforcement": "error",
      "format": "date",
      "key": "family",
      "kind": "string",
      "label": "Attacker Name",
      "maxLength": 0,
      "numberConstraint": {
        "integer": true,
        "max": 0,
        "min": 0
      },
      "properties": {
        "property1": {
          "allowedValues": [
            "low",
            "medium",
            "high",
            "critical"
          ],
          "annotations": {
            "confidence": true,
            "tlp": true
          },
          "deprecated": true,
          "deprecatedValues": [
            "string"
          ],
          "element": {
            "allowedValues": [
              "low",
              "medium",
              "high",
              "critical"
            ],
            "annotations": {
              "confidence": true,
              "tlp": true
            },
            "deprecated": true,
            "deprecatedValues": [
              "string"
            ],
            "element": {
              "allowedValues": [
                "low",
                "medium",
                "high",
                "critical"
              ],
              "annotations": {},
              "deprecated": true,
              "deprecatedValues": [
                null
              ],
              "element": {
                "allowedValues": [],
                "annotations": {},
                "deprecatedValues": [],
                "element": {},
                "numberConstraint": {},
                "properties": {}
              },
              "enforcement": "error",
              "format": "date",
              "key": "family",
              "kind": "string",
              "label": "Attacker Name",
              "maxLength": 0,
              "numberConstraint": {},
              "properties": {},
              "required": true
            },
            "enforcement": "error",
            "format": "date",
            "key": "family",
            "kind": "string",
            "label": "Attacker Name",
            "maxLength": 0,
            "numberConstraint": {
              "integer": true,
              "max": 0,
              "min": 0
            },
            "properties": {},
            "required": true
          },
          "enforcement": "error",
          "format": "date",
          "key": "family",
          "kind": "string",
          "label": "Attacker Name",
          "maxLength": 0,
          "numberConstraint": {
            "integer": true,
            "max": 0,
            "min": 0
          },
          "properties": {},
          "required": true
        },
        "property2": {
          "allowedValues": [
            "low",
            "medium",
            "high",
            "critical"
          ],
          "annotations": {
            "confidence": true,
            "tlp": true
          },
          "deprecated": true,
          "deprecatedValues": [
            "string"
          ],
          "element": {
            "allowedValues": [
              "low",
              "medium",
              "high",
              "critical"
            ],
            "annotations": {
              "confidence": true,
              "tlp": true
            },
            "deprecated": true,
            "deprecatedValues": [
              "string"
            ],
            "element": {
              "allowedValues": [
                "low",
                "medium",
                "high",
                "critical"
              ],
              "annotations": {},
              "deprecated": true,
              "deprecatedValues": [
                null
              ],
              "element": {
                "allowedValues": [],
                "annotations": {},
                "deprecatedValues": [],
                "element": {},
                "numberConstraint": {},
                "properties": {}
              },
              "enforcement": "error",
              "format": "date",
              "key": "family",
              "kind": "string",
              "label": "Attacker Name",
              "maxLength": 0,
              "numberConstraint": {},
              "properties": {},
              "required": true
            },
            "enforcement": "error",
            "format": "date",
            "key": "family",
            "kind": "string",
            "label": "Attacker Name",
            "maxLength": 0,
            "numberConstraint": {
              "integer": true,
              "max": 0,
              "min": 0
            },
            "properties": {},
            "required": true
          },
          "enforcement": "error",
          "format": "date",
          "key": "family",
          "kind": "string",
          "label": "Attacker Name",
          "maxLength": 0,
          "numberConstraint": {
            "integer": true,
            "max": 0,
            "min": 0
          },
          "properties": {},
          "required": true
        }
      },
      "required": true
    }
  ],
  "updatedAt": "string",
  "uuid": "12345678-1234-1234-1234-1234567890ab"
}
```

- `name` (`get_TagCategoryDetail.response.200.name`; string, required)
  - example: `"Actor"`
- `uuid` (`get_TagCategoryDetail.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `createdAt` (`get_TagCategoryDetail.response.200.createdAt`; string, optional)
- `description` (`get_TagCategoryDetail.response.200.description`; string, optional)
- `schema` (`get_TagCategoryDetail.response.200.schema`; array of object, optional, nullable) — Parsed FieldDefinition[] defining custom fields for this category, or null if none.
  - `key` (`get_TagCategoryDetail.response.200.schema.key`; string, required)
    - pattern: `^[a-zA-Z][a-zA-Z0-9_]{0,63}$` · example: `"family"`
  - `kind` (`get_TagCategoryDetail.response.200.schema.kind`; string, required)
    - one of `"string"`, `"number"`, `"enum"`, `"date"`, `"array"`, `"object"` · example: `"string"`
  - `allowedValues` (`get_TagCategoryDetail.response.200.schema.allowedValues`; array of string, optional)
    - example: `["low","medium","high","critical"]`
  - `annotations` (`get_TagCategoryDetail.response.200.schema.annotations`; object, optional)
    - `confidence` (`get_TagCategoryDetail.response.200.schema.annotations.confidence`; boolean, optional)
    - `tlp` (`get_TagCategoryDetail.response.200.schema.annotations.tlp`; boolean, optional)
  - `deprecated` (`get_TagCategoryDetail.response.200.schema.deprecated`; boolean, optional) — Marks a field as unavailable for new values while retaining its definition for historical values.
  - `deprecatedValues` (`get_TagCategoryDetail.response.200.schema.deprecatedValues`; array of string, optional) — Enum values unavailable for new writes but retained in allowedValues for historical display.
  - `element` (`get_TagCategoryDetail.response.200.schema.element`; object, optional) — Nested FieldDefinition describing the element type of an array field. Required when kind is 'array'. See FieldDefinition (recursive).
    - `key` (`get_TagCategoryDetail.response.200.schema.element.key`; string, required)
      - pattern: `^[a-zA-Z][a-zA-Z0-9_]{0,63}$` · example: `"family"`
    - `kind` (`get_TagCategoryDetail.response.200.schema.element.kind`; string, required)
      - one of `"string"`, `"number"`, `"enum"`, `"date"`, `"array"`, `"object"` · example: `"string"`
    - `allowedValues` (`get_TagCategoryDetail.response.200.schema.element.allowedValues`; array of string, optional)
      - example: `["low","medium","high","critical"]`
    - `annotations` (`get_TagCategoryDetail.response.200.schema.element.annotations`; object, optional)
      - `confidence` (`get_TagCategoryDetail.response.200.schema.element.annotations.confidence`; boolean, optional)
      - `tlp` (`get_TagCategoryDetail.response.200.schema.element.annotations.tlp`; boolean, optional)
    - `deprecated` (`get_TagCategoryDetail.response.200.schema.element.deprecated`; boolean, optional) — Marks a field as unavailable for new values while retaining its definition for historical values.
    - `deprecatedValues` (`get_TagCategoryDetail.response.200.schema.element.deprecatedValues`; array of string, optional) — Enum values unavailable for new writes but retained in allowedValues for historical display.
    - `element` (`get_TagCategoryDetail.response.200.schema.element.element`; object, optional) — Nested FieldDefinition describing the element type of an array field. Required when kind is 'array'. See FieldDefinition (recursive).
    - `enforcement` (`get_TagCategoryDetail.response.200.schema.element.enforcement`; string, optional)
      - one of `"error"`, `"warn"`, `"off"`
    - `format` (`get_TagCategoryDetail.response.200.schema.element.format`; string, optional)
      - one of `"date"`, `"url"`, `"duration"`, `"country"`
    - `label` (`get_TagCategoryDetail.response.200.schema.element.label`; string, optional)
      - maxLength: `128` · minLength: `1` · example: `"Attacker Name"`
    - `maxLength` (`get_TagCategoryDetail.response.200.schema.element.maxLength`; integer, optional)
      - minimum: `0`
    - `numberConstraint` (`get_TagCategoryDetail.response.200.schema.element.numberConstraint`; object, optional)
      - `integer` (`get_TagCategoryDetail.response.200.schema.element.numberConstraint.integer`; boolean, optional)
      - `max` (`get_TagCategoryDetail.response.200.schema.element.numberConstraint.max`; number, optional)
      - `min` (`get_TagCategoryDetail.response.200.schema.element.numberConstraint.min`; number, optional)
    - `properties` (`get_TagCategoryDetail.response.200.schema.element.properties`; map of cloudforce-one-events\_FieldDefinition, optional) — Map of property key to FieldDefinition for object fields. Required when kind is 'object'. See FieldDefinition (recursive).
    - `required` (`get_TagCategoryDetail.response.200.schema.element.required`; boolean, optional)
  - `enforcement` (`get_TagCategoryDetail.response.200.schema.enforcement`; string, optional)
    - one of `"error"`, `"warn"`, `"off"`
  - `format` (`get_TagCategoryDetail.response.200.schema.format`; string, optional)
    - one of `"date"`, `"url"`, `"duration"`, `"country"`
  - `label` (`get_TagCategoryDetail.response.200.schema.label`; string, optional)
    - maxLength: `128` · minLength: `1` · example: `"Attacker Name"`
  - `maxLength` (`get_TagCategoryDetail.response.200.schema.maxLength`; integer, optional)
    - minimum: `0`
  - `numberConstraint` (`get_TagCategoryDetail.response.200.schema.numberConstraint`; object, optional)
    - `integer` (`get_TagCategoryDetail.response.200.schema.numberConstraint.integer`; boolean, optional)
    - `max` (`get_TagCategoryDetail.response.200.schema.numberConstraint.max`; number, optional)
    - `min` (`get_TagCategoryDetail.response.200.schema.numberConstraint.min`; number, optional)
  - `properties` (`get_TagCategoryDetail.response.200.schema.properties`; map of cloudforce-one-events\_FieldDefinition, optional) — Map of property key to FieldDefinition for object fields. Required when kind is 'object'. See FieldDefinition (recursive).
  - `required` (`get_TagCategoryDetail.response.200.schema.required`; boolean, optional)
- `updatedAt` (`get_TagCategoryDetail.response.200.updatedAt`; string, optional)

### 404

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`get_TagCategoryDetail.response.404.errors`; array of object, required)
  - `message` (`get_TagCategoryDetail.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_TagCategoryDetail.response.404.result`; object, required)
- `success` (`get_TagCategoryDetail.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/categories/methods/get/index.md
