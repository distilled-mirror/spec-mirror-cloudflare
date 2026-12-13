---
title: "Update a tag category"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a tag category

Path: API Reference › Cloudforce One › Threat Intel › Tags › Categories

`PATCH /accounts/{account_id}/cloudforce-one/events/tag-categories/{category_uuid}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tag-categories/{category_uuid}`

Updates the given fields of a tag category and leaves the other fields unchanged.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_TagCategoryUpdate.path.account_id`; string, required) — Account ID.
- `category_uuid` (`patch_TagCategoryUpdate.path.category_uuid`; string, required) — Tag Category UUID.

## Request body

- `description` (`patch_TagCategoryUpdate.description`; string, optional)
- `name` (`patch_TagCategoryUpdate.name`; string, optional)
- `schema` (`patch_TagCategoryUpdate.schema`; array of object, optional) — Optional array of FieldDefinition objects. When provided, replaces the existing field schema. When omitted, the existing schema is preserved.
  - `key` (`patch_TagCategoryUpdate.schema.key`; string, required)
    - pattern: `^[a-zA-Z][a-zA-Z0-9_]{0,63}$` · example: `"family"`
  - `kind` (`patch_TagCategoryUpdate.schema.kind`; string, required)
    - one of `"string"`, `"number"`, `"enum"`, `"date"`, `"array"`, `"object"` · example: `"string"`
  - `allowedValues` (`patch_TagCategoryUpdate.schema.allowedValues`; array of string, optional)
    - example: `["low","medium","high","critical"]`
  - `annotations` (`patch_TagCategoryUpdate.schema.annotations`; object, optional)
    - `confidence` (`patch_TagCategoryUpdate.schema.annotations.confidence`; boolean, optional)
    - `tlp` (`patch_TagCategoryUpdate.schema.annotations.tlp`; boolean, optional)
  - `deprecated` (`patch_TagCategoryUpdate.schema.deprecated`; boolean, optional) — Marks a field as unavailable for new values while retaining its definition for historical values.
  - `deprecatedValues` (`patch_TagCategoryUpdate.schema.deprecatedValues`; array of string, optional) — Enum values unavailable for new writes but retained in allowedValues for historical display.
  - `element` (`patch_TagCategoryUpdate.schema.element`; object, optional) — Nested FieldDefinition describing the element type of an array field. Required when kind is 'array'. See FieldDefinition (recursive).
    - `key` (`patch_TagCategoryUpdate.schema.element.key`; string, required)
      - pattern: `^[a-zA-Z][a-zA-Z0-9_]{0,63}$` · example: `"family"`
    - `kind` (`patch_TagCategoryUpdate.schema.element.kind`; string, required)
      - one of `"string"`, `"number"`, `"enum"`, `"date"`, `"array"`, `"object"` · example: `"string"`
    - `allowedValues` (`patch_TagCategoryUpdate.schema.element.allowedValues`; array of string, optional)
      - example: `["low","medium","high","critical"]`
    - `annotations` (`patch_TagCategoryUpdate.schema.element.annotations`; object, optional)
      - `confidence` (`patch_TagCategoryUpdate.schema.element.annotations.confidence`; boolean, optional)
      - `tlp` (`patch_TagCategoryUpdate.schema.element.annotations.tlp`; boolean, optional)
    - `deprecated` (`patch_TagCategoryUpdate.schema.element.deprecated`; boolean, optional) — Marks a field as unavailable for new values while retaining its definition for historical values.
    - `deprecatedValues` (`patch_TagCategoryUpdate.schema.element.deprecatedValues`; array of string, optional) — Enum values unavailable for new writes but retained in allowedValues for historical display.
    - `element` (`patch_TagCategoryUpdate.schema.element.element`; object, optional) — Nested FieldDefinition describing the element type of an array field. Required when kind is 'array'. See FieldDefinition (recursive).
    - `enforcement` (`patch_TagCategoryUpdate.schema.element.enforcement`; string, optional)
      - one of `"error"`, `"warn"`, `"off"`
    - `format` (`patch_TagCategoryUpdate.schema.element.format`; string, optional)
      - one of `"date"`, `"url"`, `"duration"`, `"country"`
    - `label` (`patch_TagCategoryUpdate.schema.element.label`; string, optional)
      - maxLength: `128` · minLength: `1` · example: `"Attacker Name"`
    - `maxLength` (`patch_TagCategoryUpdate.schema.element.maxLength`; integer, optional)
      - minimum: `0`
    - `numberConstraint` (`patch_TagCategoryUpdate.schema.element.numberConstraint`; object, optional)
      - `integer` (`patch_TagCategoryUpdate.schema.element.numberConstraint.integer`; boolean, optional)
      - `max` (`patch_TagCategoryUpdate.schema.element.numberConstraint.max`; number, optional)
      - `min` (`patch_TagCategoryUpdate.schema.element.numberConstraint.min`; number, optional)
    - `properties` (`patch_TagCategoryUpdate.schema.element.properties`; map of cloudforce-one-events\_FieldDefinition, optional) — Map of property key to FieldDefinition for object fields. Required when kind is 'object'. See FieldDefinition (recursive).
    - `required` (`patch_TagCategoryUpdate.schema.element.required`; boolean, optional)
  - `enforcement` (`patch_TagCategoryUpdate.schema.enforcement`; string, optional)
    - one of `"error"`, `"warn"`, `"off"`
  - `format` (`patch_TagCategoryUpdate.schema.format`; string, optional)
    - one of `"date"`, `"url"`, `"duration"`, `"country"`
  - `label` (`patch_TagCategoryUpdate.schema.label`; string, optional)
    - maxLength: `128` · minLength: `1` · example: `"Attacker Name"`
  - `maxLength` (`patch_TagCategoryUpdate.schema.maxLength`; integer, optional)
    - minimum: `0`
  - `numberConstraint` (`patch_TagCategoryUpdate.schema.numberConstraint`; object, optional)
    - `integer` (`patch_TagCategoryUpdate.schema.numberConstraint.integer`; boolean, optional)
    - `max` (`patch_TagCategoryUpdate.schema.numberConstraint.max`; number, optional)
    - `min` (`patch_TagCategoryUpdate.schema.numberConstraint.min`; number, optional)
  - `properties` (`patch_TagCategoryUpdate.schema.properties`; map of cloudforce-one-events\_FieldDefinition, optional) — Map of property key to FieldDefinition for object fields. Required when kind is 'object'. See FieldDefinition (recursive).
  - `required` (`patch_TagCategoryUpdate.schema.required`; boolean, optional)

## Example request

```json
{
  "description": "string",
  "name": "string",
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
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags categories edit <category-uuid>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tag-categories/$CATEGORY_UUID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Returns the updated tag category.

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

- `name` (`patch_TagCategoryUpdate.response.200.name`; string, required)
  - example: `"Actor"`
- `uuid` (`patch_TagCategoryUpdate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `createdAt` (`patch_TagCategoryUpdate.response.200.createdAt`; string, optional)
- `description` (`patch_TagCategoryUpdate.response.200.description`; string, optional)
- `schema` (`patch_TagCategoryUpdate.response.200.schema`; array of object, optional, nullable) — Parsed FieldDefinition[] defining custom fields for this category, or null if none.
  - `key` (`patch_TagCategoryUpdate.response.200.schema.key`; string, required)
    - pattern: `^[a-zA-Z][a-zA-Z0-9_]{0,63}$` · example: `"family"`
  - `kind` (`patch_TagCategoryUpdate.response.200.schema.kind`; string, required)
    - one of `"string"`, `"number"`, `"enum"`, `"date"`, `"array"`, `"object"` · example: `"string"`
  - `allowedValues` (`patch_TagCategoryUpdate.response.200.schema.allowedValues`; array of string, optional)
    - example: `["low","medium","high","critical"]`
  - `annotations` (`patch_TagCategoryUpdate.response.200.schema.annotations`; object, optional)
    - `confidence` (`patch_TagCategoryUpdate.response.200.schema.annotations.confidence`; boolean, optional)
    - `tlp` (`patch_TagCategoryUpdate.response.200.schema.annotations.tlp`; boolean, optional)
  - `deprecated` (`patch_TagCategoryUpdate.response.200.schema.deprecated`; boolean, optional) — Marks a field as unavailable for new values while retaining its definition for historical values.
  - `deprecatedValues` (`patch_TagCategoryUpdate.response.200.schema.deprecatedValues`; array of string, optional) — Enum values unavailable for new writes but retained in allowedValues for historical display.
  - `element` (`patch_TagCategoryUpdate.response.200.schema.element`; object, optional) — Nested FieldDefinition describing the element type of an array field. Required when kind is 'array'. See FieldDefinition (recursive).
    - `key` (`patch_TagCategoryUpdate.response.200.schema.element.key`; string, required)
      - pattern: `^[a-zA-Z][a-zA-Z0-9_]{0,63}$` · example: `"family"`
    - `kind` (`patch_TagCategoryUpdate.response.200.schema.element.kind`; string, required)
      - one of `"string"`, `"number"`, `"enum"`, `"date"`, `"array"`, `"object"` · example: `"string"`
    - `allowedValues` (`patch_TagCategoryUpdate.response.200.schema.element.allowedValues`; array of string, optional)
      - example: `["low","medium","high","critical"]`
    - `annotations` (`patch_TagCategoryUpdate.response.200.schema.element.annotations`; object, optional)
      - `confidence` (`patch_TagCategoryUpdate.response.200.schema.element.annotations.confidence`; boolean, optional)
      - `tlp` (`patch_TagCategoryUpdate.response.200.schema.element.annotations.tlp`; boolean, optional)
    - `deprecated` (`patch_TagCategoryUpdate.response.200.schema.element.deprecated`; boolean, optional) — Marks a field as unavailable for new values while retaining its definition for historical values.
    - `deprecatedValues` (`patch_TagCategoryUpdate.response.200.schema.element.deprecatedValues`; array of string, optional) — Enum values unavailable for new writes but retained in allowedValues for historical display.
    - `element` (`patch_TagCategoryUpdate.response.200.schema.element.element`; object, optional) — Nested FieldDefinition describing the element type of an array field. Required when kind is 'array'. See FieldDefinition (recursive).
    - `enforcement` (`patch_TagCategoryUpdate.response.200.schema.element.enforcement`; string, optional)
      - one of `"error"`, `"warn"`, `"off"`
    - `format` (`patch_TagCategoryUpdate.response.200.schema.element.format`; string, optional)
      - one of `"date"`, `"url"`, `"duration"`, `"country"`
    - `label` (`patch_TagCategoryUpdate.response.200.schema.element.label`; string, optional)
      - maxLength: `128` · minLength: `1` · example: `"Attacker Name"`
    - `maxLength` (`patch_TagCategoryUpdate.response.200.schema.element.maxLength`; integer, optional)
      - minimum: `0`
    - `numberConstraint` (`patch_TagCategoryUpdate.response.200.schema.element.numberConstraint`; object, optional)
      - `integer` (`patch_TagCategoryUpdate.response.200.schema.element.numberConstraint.integer`; boolean, optional)
      - `max` (`patch_TagCategoryUpdate.response.200.schema.element.numberConstraint.max`; number, optional)
      - `min` (`patch_TagCategoryUpdate.response.200.schema.element.numberConstraint.min`; number, optional)
    - `properties` (`patch_TagCategoryUpdate.response.200.schema.element.properties`; map of cloudforce-one-events\_FieldDefinition, optional) — Map of property key to FieldDefinition for object fields. Required when kind is 'object'. See FieldDefinition (recursive).
    - `required` (`patch_TagCategoryUpdate.response.200.schema.element.required`; boolean, optional)
  - `enforcement` (`patch_TagCategoryUpdate.response.200.schema.enforcement`; string, optional)
    - one of `"error"`, `"warn"`, `"off"`
  - `format` (`patch_TagCategoryUpdate.response.200.schema.format`; string, optional)
    - one of `"date"`, `"url"`, `"duration"`, `"country"`
  - `label` (`patch_TagCategoryUpdate.response.200.schema.label`; string, optional)
    - maxLength: `128` · minLength: `1` · example: `"Attacker Name"`
  - `maxLength` (`patch_TagCategoryUpdate.response.200.schema.maxLength`; integer, optional)
    - minimum: `0`
  - `numberConstraint` (`patch_TagCategoryUpdate.response.200.schema.numberConstraint`; object, optional)
    - `integer` (`patch_TagCategoryUpdate.response.200.schema.numberConstraint.integer`; boolean, optional)
    - `max` (`patch_TagCategoryUpdate.response.200.schema.numberConstraint.max`; number, optional)
    - `min` (`patch_TagCategoryUpdate.response.200.schema.numberConstraint.min`; number, optional)
  - `properties` (`patch_TagCategoryUpdate.response.200.schema.properties`; map of cloudforce-one-events\_FieldDefinition, optional) — Map of property key to FieldDefinition for object fields. Required when kind is 'object'. See FieldDefinition (recursive).
  - `required` (`patch_TagCategoryUpdate.response.200.schema.required`; boolean, optional)
- `updatedAt` (`patch_TagCategoryUpdate.response.200.updatedAt`; string, optional)

### 400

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

- `errors` (`patch_TagCategoryUpdate.response.400.errors`; array of object, required)
  - `message` (`patch_TagCategoryUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_TagCategoryUpdate.response.400.result`; object, required)
- `success` (`patch_TagCategoryUpdate.response.400.success`; boolean, required)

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

- `errors` (`patch_TagCategoryUpdate.response.404.errors`; array of object, required)
  - `message` (`patch_TagCategoryUpdate.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_TagCategoryUpdate.response.404.result`; object, required)
- `success` (`patch_TagCategoryUpdate.response.404.success`; boolean, required)

### 409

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

- `errors` (`patch_TagCategoryUpdate.response.409.errors`; array of object, required)
  - `message` (`patch_TagCategoryUpdate.response.409.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_TagCategoryUpdate.response.409.result`; object, required)
- `success` (`patch_TagCategoryUpdate.response.409.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/categories/methods/edit/index.md
