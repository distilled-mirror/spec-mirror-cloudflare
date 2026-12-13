---
title: "Create a tag category"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a tag category

Path: API Reference › Cloudforce One › Threat Intel › Tags › Categories

`POST /accounts/{account_id}/cloudforce-one/events/tags/categories/create`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tags/categories/create`

Creates a tag category. Use `schema` to define the custom fields its tags can have.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_TagCategoryCreate.path.account_id`; string, required) — Account ID.

## Request body

- `name` (`post_TagCategoryCreate.name`; string, required)
  - example: `"Actor"`
- `description` (`post_TagCategoryCreate.description`; string, optional)
- `schema` (`post_TagCategoryCreate.schema`; array of object, optional) — Optional array of FieldDefinition objects defining custom fields for tags in this category. Persisted as JSON; returned as a parsed array.
  - `key` (`post_TagCategoryCreate.schema.key`; string, required)
    - pattern: `^[a-zA-Z][a-zA-Z0-9_]{0,63}$` · example: `"family"`
  - `kind` (`post_TagCategoryCreate.schema.kind`; string, required)
    - one of `"string"`, `"number"`, `"enum"`, `"date"`, `"array"`, `"object"` · example: `"string"`
  - `allowedValues` (`post_TagCategoryCreate.schema.allowedValues`; array of string, optional)
    - example: `["low","medium","high","critical"]`
  - `annotations` (`post_TagCategoryCreate.schema.annotations`; object, optional)
    - `confidence` (`post_TagCategoryCreate.schema.annotations.confidence`; boolean, optional)
    - `tlp` (`post_TagCategoryCreate.schema.annotations.tlp`; boolean, optional)
  - `deprecated` (`post_TagCategoryCreate.schema.deprecated`; boolean, optional) — Marks a field as unavailable for new values while retaining its definition for historical values.
  - `deprecatedValues` (`post_TagCategoryCreate.schema.deprecatedValues`; array of string, optional) — Enum values unavailable for new writes but retained in allowedValues for historical display.
  - `element` (`post_TagCategoryCreate.schema.element`; object, optional) — Nested FieldDefinition describing the element type of an array field. Required when kind is 'array'. See FieldDefinition (recursive).
    - `key` (`post_TagCategoryCreate.schema.element.key`; string, required)
      - pattern: `^[a-zA-Z][a-zA-Z0-9_]{0,63}$` · example: `"family"`
    - `kind` (`post_TagCategoryCreate.schema.element.kind`; string, required)
      - one of `"string"`, `"number"`, `"enum"`, `"date"`, `"array"`, `"object"` · example: `"string"`
    - `allowedValues` (`post_TagCategoryCreate.schema.element.allowedValues`; array of string, optional)
      - example: `["low","medium","high","critical"]`
    - `annotations` (`post_TagCategoryCreate.schema.element.annotations`; object, optional)
      - `confidence` (`post_TagCategoryCreate.schema.element.annotations.confidence`; boolean, optional)
      - `tlp` (`post_TagCategoryCreate.schema.element.annotations.tlp`; boolean, optional)
    - `deprecated` (`post_TagCategoryCreate.schema.element.deprecated`; boolean, optional) — Marks a field as unavailable for new values while retaining its definition for historical values.
    - `deprecatedValues` (`post_TagCategoryCreate.schema.element.deprecatedValues`; array of string, optional) — Enum values unavailable for new writes but retained in allowedValues for historical display.
    - `element` (`post_TagCategoryCreate.schema.element.element`; object, optional) — Nested FieldDefinition describing the element type of an array field. Required when kind is 'array'. See FieldDefinition (recursive).
    - `enforcement` (`post_TagCategoryCreate.schema.element.enforcement`; string, optional)
      - one of `"error"`, `"warn"`, `"off"`
    - `format` (`post_TagCategoryCreate.schema.element.format`; string, optional)
      - one of `"date"`, `"url"`, `"duration"`, `"country"`
    - `label` (`post_TagCategoryCreate.schema.element.label`; string, optional)
      - maxLength: `128` · minLength: `1` · example: `"Attacker Name"`
    - `maxLength` (`post_TagCategoryCreate.schema.element.maxLength`; integer, optional)
      - minimum: `0`
    - `numberConstraint` (`post_TagCategoryCreate.schema.element.numberConstraint`; object, optional)
      - `integer` (`post_TagCategoryCreate.schema.element.numberConstraint.integer`; boolean, optional)
      - `max` (`post_TagCategoryCreate.schema.element.numberConstraint.max`; number, optional)
      - `min` (`post_TagCategoryCreate.schema.element.numberConstraint.min`; number, optional)
    - `properties` (`post_TagCategoryCreate.schema.element.properties`; map of cloudforce-one-events\_FieldDefinition, optional) — Map of property key to FieldDefinition for object fields. Required when kind is 'object'. See FieldDefinition (recursive).
    - `required` (`post_TagCategoryCreate.schema.element.required`; boolean, optional)
  - `enforcement` (`post_TagCategoryCreate.schema.enforcement`; string, optional)
    - one of `"error"`, `"warn"`, `"off"`
  - `format` (`post_TagCategoryCreate.schema.format`; string, optional)
    - one of `"date"`, `"url"`, `"duration"`, `"country"`
  - `label` (`post_TagCategoryCreate.schema.label`; string, optional)
    - maxLength: `128` · minLength: `1` · example: `"Attacker Name"`
  - `maxLength` (`post_TagCategoryCreate.schema.maxLength`; integer, optional)
    - minimum: `0`
  - `numberConstraint` (`post_TagCategoryCreate.schema.numberConstraint`; object, optional)
    - `integer` (`post_TagCategoryCreate.schema.numberConstraint.integer`; boolean, optional)
    - `max` (`post_TagCategoryCreate.schema.numberConstraint.max`; number, optional)
    - `min` (`post_TagCategoryCreate.schema.numberConstraint.min`; number, optional)
  - `properties` (`post_TagCategoryCreate.schema.properties`; map of cloudforce-one-events\_FieldDefinition, optional) — Map of property key to FieldDefinition for object fields. Required when kind is 'object'. See FieldDefinition (recursive).
  - `required` (`post_TagCategoryCreate.schema.required`; boolean, optional)

## Example request

```json
{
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
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags categories create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tags/categories/create \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Actor"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const category = await client.cloudforceOne.threatEvents.tags.categories.create({
  account_id: 'account_id',
  name: 'Actor',
});

console.log(category.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
category = client.cloudforce_one.threat_events.tags.categories.create(
    account_id="account_id",
    name="Actor",
)
print(category.uuid)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  category, err := client.CloudforceOne.ThreatEvents.Tags.Categories.New(context.TODO(), cloudforce_one.ThreatEventTagCategoryNewParams{
    AccountID: cloudflare.F("account_id"),
    Name: cloudflare.F("Actor"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", category.UUID)
}

```

## Responses

### 200

Returns the created tag category.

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

- `name` (`post_TagCategoryCreate.response.200.name`; string, required)
  - example: `"Actor"`
- `uuid` (`post_TagCategoryCreate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `createdAt` (`post_TagCategoryCreate.response.200.createdAt`; string, optional)
- `description` (`post_TagCategoryCreate.response.200.description`; string, optional)
- `schema` (`post_TagCategoryCreate.response.200.schema`; array of object, optional, nullable) — Parsed FieldDefinition[] defining custom fields for this category, or null if none.
  - `key` (`post_TagCategoryCreate.response.200.schema.key`; string, required)
    - pattern: `^[a-zA-Z][a-zA-Z0-9_]{0,63}$` · example: `"family"`
  - `kind` (`post_TagCategoryCreate.response.200.schema.kind`; string, required)
    - one of `"string"`, `"number"`, `"enum"`, `"date"`, `"array"`, `"object"` · example: `"string"`
  - `allowedValues` (`post_TagCategoryCreate.response.200.schema.allowedValues`; array of string, optional)
    - example: `["low","medium","high","critical"]`
  - `annotations` (`post_TagCategoryCreate.response.200.schema.annotations`; object, optional)
    - `confidence` (`post_TagCategoryCreate.response.200.schema.annotations.confidence`; boolean, optional)
    - `tlp` (`post_TagCategoryCreate.response.200.schema.annotations.tlp`; boolean, optional)
  - `deprecated` (`post_TagCategoryCreate.response.200.schema.deprecated`; boolean, optional) — Marks a field as unavailable for new values while retaining its definition for historical values.
  - `deprecatedValues` (`post_TagCategoryCreate.response.200.schema.deprecatedValues`; array of string, optional) — Enum values unavailable for new writes but retained in allowedValues for historical display.
  - `element` (`post_TagCategoryCreate.response.200.schema.element`; object, optional) — Nested FieldDefinition describing the element type of an array field. Required when kind is 'array'. See FieldDefinition (recursive).
    - `key` (`post_TagCategoryCreate.response.200.schema.element.key`; string, required)
      - pattern: `^[a-zA-Z][a-zA-Z0-9_]{0,63}$` · example: `"family"`
    - `kind` (`post_TagCategoryCreate.response.200.schema.element.kind`; string, required)
      - one of `"string"`, `"number"`, `"enum"`, `"date"`, `"array"`, `"object"` · example: `"string"`
    - `allowedValues` (`post_TagCategoryCreate.response.200.schema.element.allowedValues`; array of string, optional)
      - example: `["low","medium","high","critical"]`
    - `annotations` (`post_TagCategoryCreate.response.200.schema.element.annotations`; object, optional)
      - `confidence` (`post_TagCategoryCreate.response.200.schema.element.annotations.confidence`; boolean, optional)
      - `tlp` (`post_TagCategoryCreate.response.200.schema.element.annotations.tlp`; boolean, optional)
    - `deprecated` (`post_TagCategoryCreate.response.200.schema.element.deprecated`; boolean, optional) — Marks a field as unavailable for new values while retaining its definition for historical values.
    - `deprecatedValues` (`post_TagCategoryCreate.response.200.schema.element.deprecatedValues`; array of string, optional) — Enum values unavailable for new writes but retained in allowedValues for historical display.
    - `element` (`post_TagCategoryCreate.response.200.schema.element.element`; object, optional) — Nested FieldDefinition describing the element type of an array field. Required when kind is 'array'. See FieldDefinition (recursive).
    - `enforcement` (`post_TagCategoryCreate.response.200.schema.element.enforcement`; string, optional)
      - one of `"error"`, `"warn"`, `"off"`
    - `format` (`post_TagCategoryCreate.response.200.schema.element.format`; string, optional)
      - one of `"date"`, `"url"`, `"duration"`, `"country"`
    - `label` (`post_TagCategoryCreate.response.200.schema.element.label`; string, optional)
      - maxLength: `128` · minLength: `1` · example: `"Attacker Name"`
    - `maxLength` (`post_TagCategoryCreate.response.200.schema.element.maxLength`; integer, optional)
      - minimum: `0`
    - `numberConstraint` (`post_TagCategoryCreate.response.200.schema.element.numberConstraint`; object, optional)
      - `integer` (`post_TagCategoryCreate.response.200.schema.element.numberConstraint.integer`; boolean, optional)
      - `max` (`post_TagCategoryCreate.response.200.schema.element.numberConstraint.max`; number, optional)
      - `min` (`post_TagCategoryCreate.response.200.schema.element.numberConstraint.min`; number, optional)
    - `properties` (`post_TagCategoryCreate.response.200.schema.element.properties`; map of cloudforce-one-events\_FieldDefinition, optional) — Map of property key to FieldDefinition for object fields. Required when kind is 'object'. See FieldDefinition (recursive).
    - `required` (`post_TagCategoryCreate.response.200.schema.element.required`; boolean, optional)
  - `enforcement` (`post_TagCategoryCreate.response.200.schema.enforcement`; string, optional)
    - one of `"error"`, `"warn"`, `"off"`
  - `format` (`post_TagCategoryCreate.response.200.schema.format`; string, optional)
    - one of `"date"`, `"url"`, `"duration"`, `"country"`
  - `label` (`post_TagCategoryCreate.response.200.schema.label`; string, optional)
    - maxLength: `128` · minLength: `1` · example: `"Attacker Name"`
  - `maxLength` (`post_TagCategoryCreate.response.200.schema.maxLength`; integer, optional)
    - minimum: `0`
  - `numberConstraint` (`post_TagCategoryCreate.response.200.schema.numberConstraint`; object, optional)
    - `integer` (`post_TagCategoryCreate.response.200.schema.numberConstraint.integer`; boolean, optional)
    - `max` (`post_TagCategoryCreate.response.200.schema.numberConstraint.max`; number, optional)
    - `min` (`post_TagCategoryCreate.response.200.schema.numberConstraint.min`; number, optional)
  - `properties` (`post_TagCategoryCreate.response.200.schema.properties`; map of cloudforce-one-events\_FieldDefinition, optional) — Map of property key to FieldDefinition for object fields. Required when kind is 'object'. See FieldDefinition (recursive).
  - `required` (`post_TagCategoryCreate.response.200.schema.required`; boolean, optional)
- `updatedAt` (`post_TagCategoryCreate.response.200.updatedAt`; string, optional)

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

- `errors` (`post_TagCategoryCreate.response.400.errors`; array of object, required)
  - `message` (`post_TagCategoryCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_TagCategoryCreate.response.400.result`; object, required)
- `success` (`post_TagCategoryCreate.response.400.success`; boolean, required)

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

- `errors` (`post_TagCategoryCreate.response.409.errors`; array of object, required)
  - `message` (`post_TagCategoryCreate.response.409.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_TagCategoryCreate.response.409.result`; object, required)
- `success` (`post_TagCategoryCreate.response.409.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/categories/methods/create/index.md
