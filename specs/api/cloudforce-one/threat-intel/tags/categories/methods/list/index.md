---
title: "List tag categories"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List tag categories

Path: API Reference › Cloudforce One › Threat Intel › Tags › Categories

`GET /accounts/{account_id}/cloudforce-one/events/tags/categories`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tags/categories`

Lists the account's tag categories. Use `search` to filter them.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TagCategoryList.path.account_id`; string, required) — Account ID.

## Query parameters

- `search` (`get_TagCategoryList.query.search`; string, optional)

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags categories list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tags/categories \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const categories = await client.cloudforceOne.threatEvents.tags.categories.list({
  account_id: 'account_id',
});

console.log(categories.categories);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
categories = client.cloudforce_one.threat_events.tags.categories.list(
    account_id="account_id",
)
print(categories.categories)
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
  categories, err := client.CloudforceOne.ThreatEvents.Tags.Categories.List(context.TODO(), cloudforce_one.ThreatEventTagCategoryListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", categories.Categories)
}

```

## Responses

### 200

Returns a list of tag categories.

#### Example

```json
{
  "categories": [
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
        }
      ],
      "updatedAt": "string",
      "uuid": "12345678-1234-1234-1234-1234567890ab"
    }
  ]
}
```

- `categories` (`get_TagCategoryList.response.200.categories`; array of object, required)
  - `name` (`get_TagCategoryList.response.200.categories.name`; string, required)
    - example: `"Actor"`
  - `uuid` (`get_TagCategoryList.response.200.categories.uuid`; string, required)
    - example: `"12345678-1234-1234-1234-1234567890ab"`
  - `createdAt` (`get_TagCategoryList.response.200.categories.createdAt`; string, optional)
  - `description` (`get_TagCategoryList.response.200.categories.description`; string, optional)
  - `schema` (`get_TagCategoryList.response.200.categories.schema`; array of object, optional, nullable) — Parsed FieldDefinition[] defining custom fields for this category, or null if none.
    - `key` (`get_TagCategoryList.response.200.categories.schema.key`; string, required)
      - pattern: `^[a-zA-Z][a-zA-Z0-9_]{0,63}$` · example: `"family"`
    - `kind` (`get_TagCategoryList.response.200.categories.schema.kind`; string, required)
      - one of `"string"`, `"number"`, `"enum"`, `"date"`, `"array"`, `"object"` · example: `"string"`
    - `allowedValues` (`get_TagCategoryList.response.200.categories.schema.allowedValues`; array of string, optional)
      - example: `["low","medium","high","critical"]`
    - `annotations` (`get_TagCategoryList.response.200.categories.schema.annotations`; object, optional)
      - `confidence` (`get_TagCategoryList.response.200.categories.schema.annotations.confidence`; boolean, optional)
      - `tlp` (`get_TagCategoryList.response.200.categories.schema.annotations.tlp`; boolean, optional)
    - `deprecated` (`get_TagCategoryList.response.200.categories.schema.deprecated`; boolean, optional) — Marks a field as unavailable for new values while retaining its definition for historical values.
    - `deprecatedValues` (`get_TagCategoryList.response.200.categories.schema.deprecatedValues`; array of string, optional) — Enum values unavailable for new writes but retained in allowedValues for historical display.
    - `element` (`get_TagCategoryList.response.200.categories.schema.element`; object, optional) — Nested FieldDefinition describing the element type of an array field. Required when kind is 'array'. See FieldDefinition (recursive).
      - `key` (`get_TagCategoryList.response.200.categories.schema.element.key`; string, required)
        - pattern: `^[a-zA-Z][a-zA-Z0-9_]{0,63}$` · example: `"family"`
      - `kind` (`get_TagCategoryList.response.200.categories.schema.element.kind`; string, required)
        - one of `"string"`, `"number"`, `"enum"`, `"date"`, `"array"`, `"object"` · example: `"string"`
      - `allowedValues` (`get_TagCategoryList.response.200.categories.schema.element.allowedValues`; array of string, optional)
        - example: `["low","medium","high","critical"]`
      - `annotations` (`get_TagCategoryList.response.200.categories.schema.element.annotations`; object, optional)
        - `confidence` (`get_TagCategoryList.response.200.categories.schema.element.annotations.confidence`; boolean, optional)
        - `tlp` (`get_TagCategoryList.response.200.categories.schema.element.annotations.tlp`; boolean, optional)
      - `deprecated` (`get_TagCategoryList.response.200.categories.schema.element.deprecated`; boolean, optional) — Marks a field as unavailable for new values while retaining its definition for historical values.
      - `deprecatedValues` (`get_TagCategoryList.response.200.categories.schema.element.deprecatedValues`; array of string, optional) — Enum values unavailable for new writes but retained in allowedValues for historical display.
      - `element` (`get_TagCategoryList.response.200.categories.schema.element.element`; object, optional) — Nested FieldDefinition describing the element type of an array field. Required when kind is 'array'. See FieldDefinition (recursive).
      - `enforcement` (`get_TagCategoryList.response.200.categories.schema.element.enforcement`; string, optional)
        - one of `"error"`, `"warn"`, `"off"`
      - `format` (`get_TagCategoryList.response.200.categories.schema.element.format`; string, optional)
        - one of `"date"`, `"url"`, `"duration"`, `"country"`
      - `label` (`get_TagCategoryList.response.200.categories.schema.element.label`; string, optional)
        - maxLength: `128` · minLength: `1` · example: `"Attacker Name"`
      - `maxLength` (`get_TagCategoryList.response.200.categories.schema.element.maxLength`; integer, optional)
        - minimum: `0`
      - `numberConstraint` (`get_TagCategoryList.response.200.categories.schema.element.numberConstraint`; object, optional)
        - `integer` (`get_TagCategoryList.response.200.categories.schema.element.numberConstraint.integer`; boolean, optional)
        - `max` (`get_TagCategoryList.response.200.categories.schema.element.numberConstraint.max`; number, optional)
        - `min` (`get_TagCategoryList.response.200.categories.schema.element.numberConstraint.min`; number, optional)
      - `properties` (`get_TagCategoryList.response.200.categories.schema.element.properties`; map of cloudforce-one-events\_FieldDefinition, optional) — Map of property key to FieldDefinition for object fields. Required when kind is 'object'. See FieldDefinition (recursive).
      - `required` (`get_TagCategoryList.response.200.categories.schema.element.required`; boolean, optional)
    - `enforcement` (`get_TagCategoryList.response.200.categories.schema.enforcement`; string, optional)
      - one of `"error"`, `"warn"`, `"off"`
    - `format` (`get_TagCategoryList.response.200.categories.schema.format`; string, optional)
      - one of `"date"`, `"url"`, `"duration"`, `"country"`
    - `label` (`get_TagCategoryList.response.200.categories.schema.label`; string, optional)
      - maxLength: `128` · minLength: `1` · example: `"Attacker Name"`
    - `maxLength` (`get_TagCategoryList.response.200.categories.schema.maxLength`; integer, optional)
      - minimum: `0`
    - `numberConstraint` (`get_TagCategoryList.response.200.categories.schema.numberConstraint`; object, optional)
      - `integer` (`get_TagCategoryList.response.200.categories.schema.numberConstraint.integer`; boolean, optional)
      - `max` (`get_TagCategoryList.response.200.categories.schema.numberConstraint.max`; number, optional)
      - `min` (`get_TagCategoryList.response.200.categories.schema.numberConstraint.min`; number, optional)
    - `properties` (`get_TagCategoryList.response.200.categories.schema.properties`; map of cloudforce-one-events\_FieldDefinition, optional) — Map of property key to FieldDefinition for object fields. Required when kind is 'object'. See FieldDefinition (recursive).
    - `required` (`get_TagCategoryList.response.200.categories.schema.required`; boolean, optional)
  - `updatedAt` (`get_TagCategoryList.response.200.categories.updatedAt`; string, optional)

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

- `errors` (`get_TagCategoryList.response.400.errors`; array of object, required)
  - `message` (`get_TagCategoryList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_TagCategoryList.response.400.result`; object, required)
- `success` (`get_TagCategoryList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/categories/methods/list/index.md
