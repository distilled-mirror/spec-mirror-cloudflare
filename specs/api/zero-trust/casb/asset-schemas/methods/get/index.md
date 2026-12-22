---
title: "Get asset schema by asset class"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get asset schema by asset class

Path: API Reference › Zero Trust › CASB › Asset Schemas

`GET /accounts/{account_id}/data-security/posture/asset_schemas/{asset_class}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/asset_schemas/{asset_class}`

Returns the fields and related attributes a custom finding type may reference
for the given asset class (JSON Schema). Used by the custom finding types builder.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`GetAssetSchema.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`
- `asset_class` (`GetAssetSchema.path.asset_class`; string, required) — Asset class identifier (PascalCase), e.g. AnthropicApiKey.
  - example: `"AnthropicApiKey"`

## Code samples

### cf CLI

```cf
cf zero-trust casb asset-schemas get <asset-class>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/asset_schemas/$ASSET_CLASS \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const assetSchema = await client.zeroTrust.casb.posture.assetSchemas.get('AnthropicApiKey', {
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
});

console.log(assetSchema.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
asset_schema = client.zero_trust.casb.posture.asset_schemas.get(
    asset_class="AnthropicApiKey",
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
)
print(asset_schema.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  assetSchema, err := client.ZeroTrust.Casb.Posture.AssetSchemas.Get(
    context.TODO(),
    "AnthropicApiKey",
    zero_trust.CasbPostureAssetSchemaGetParams{
      AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", assetSchema.ID)
}

```

## Responses

### 200

OK: Successful HTTP request

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "asset_class": "AnthropicApiKey",
    "origin": "system",
    "schema": {
      "type": "object",
      "properties": {
        "asset": {
          "type": "object",
          "properties": {
            "createdAt": {
              "type": "string",
              "format": "date-time"
            },
            "externalId": {
              "type": "string"
            },
            "link": {
              "type": "string"
            },
            "name": {
              "type": "string"
            },
            "partialKeyHint": {
              "anyOf": [
                {
                  "type": "string"
                },
                {
                  "type": "null"
                }
              ]
            },
            "status": {
              "type": "string",
              "enum": [
                "active",
                "inactive",
                "archived"
              ]
            }
          },
          "required": [
            "name",
            "externalId",
            "link",
            "status",
            "createdAt"
          ]
        },
        "associated": {
          "type": "object",
          "properties": {
            "createdBy": {
              "description": "The user that created this API key.",
              "anyOf": [
                {
                  "properties": {
                    "addedAt": {
                      "type": "string",
                      "format": "date-time"
                    },
                    "email": {
                      "type": "string"
                    },
                    "externalId": {
                      "type": "string"
                    },
                    "link": {
                      "type": "string"
                    },
                    "name": {
                      "type": "string"
                    },
                    "role": {
                      "anyOf": [
                        {
                          "enum": [
                            "user",
                            "admin",
                            "developer",
                            "billing"
                          ],
                          "type": "string"
                        },
                        {
                          "type": "null"
                        }
                      ]
                    }
                  },
                  "required": [
                    "name",
                    "externalId",
                    "link",
                    "email",
                    "addedAt"
                  ],
                  "type": "object"
                },
                {
                  "type": "null"
                }
              ]
            },
            "workspace": {
              "description": "The workspace this API key belongs to.",
              "anyOf": [
                {
                  "properties": {
                    "archivedAt": {
                      "anyOf": [
                        {
                          "format": "date-time",
                          "type": "string"
                        },
                        {
                          "type": "null"
                        }
                      ]
                    },
                    "createdAt": {
                      "type": "string",
                      "format": "date-time"
                    },
                    "displayColor": {
                      "anyOf": [
                        {
                          "type": "string"
                        },
                        {
                          "type": "null"
                        }
                      ]
                    },
                    "externalId": {
                      "type": "string"
                    },
                    "link": {
                      "type": "string"
                    },
                    "name": {
                      "type": "string"
                    }
                  },
                  "required": [
                    "name",
                    "externalId",
                    "link",
                    "createdAt"
                  ],
                  "type": "object"
                },
                {
                  "type": "null"
                }
              ]
            }
          }
        }
      },
      "$schema": "https://json-schema.org/draft/2020-12/schema",
      "required": [
        "asset"
      ],
      "title": "anthropic_api_key"
    }
  },
  "success": true
}
```

- `errors` (`GetAssetSchema.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetAssetSchema.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetAssetSchema.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetAssetSchema.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetAssetSchema.response.200.errors.source`; object, optional)
    - `pointer` (`GetAssetSchema.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetAssetSchema.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetAssetSchema.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetAssetSchema.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetAssetSchema.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetAssetSchema.response.200.messages.source`; object, optional)
    - `pointer` (`GetAssetSchema.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetAssetSchema.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`GetAssetSchema.response.200.result`; object, optional)
  - `asset_class` (`GetAssetSchema.response.200.result.asset_class`; string, required) — Asset class identifier (PascalCase), e.g. AnthropicApiKey.
    - example: `"AnthropicApiKey"`
  - `origin` (`GetAssetSchema.response.200.result.origin`; string, required) — Who defines the asset class: `system` for built-in asset classes, `cloudflare` for asset types provided by Cloudflare, and `custom` for the account's own asset types.
    - one of `"system"`, `"cloudflare"`, `"custom"` · example: `"system"`
  - `schema` (`GetAssetSchema.response.200.result.schema`; object, required) — Fields and related attributes a custom finding type may reference for this asset class, as a JSON Schema. Top-level properties are `asset` and, when related resources exist, `associated`.
  - `content_schema` (`GetAssetSchema.response.200.result.content_schema`; object, optional) — JSON Schema subset describing the content of each asset of this type. The top level is an `object` with `properties` and an optional `required` list. Property names must be 1 to 32 letters, digits or underscores. A property may be nullable by listing `null` alongside its type.
    - example: `{"properties":{"name":{"type":"string"},"owner_email":{"type":["string","null"],"format":"email"},"public":{"type":"boolean"}},"required":["name","public"],"type":"object"}`
  - `display_name` (`GetAssetSchema.response.200.result.display_name`; string, optional) — Human-readable name. Present for `cloudflare` and `custom` asset types.
    - example: `"Custom file"`
  - `id` (`GetAssetSchema.response.200.result.id`; string, optional) — Unique identifier. Present for `cloudflare` and `custom` asset types.
    - format: `uuid` · example: `"3f1c2d6e-8b4a-4f7e-9c1d-2a5b6c7d8e9f"`
  - `version` (`GetAssetSchema.response.200.result.version`; integer, optional) — Current version. Present for `cloudflare` and `custom` asset types.
    - format: `int64` · example: `3`

### 401

Unauthorized: Authentication required

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`GetAssetSchema.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetAssetSchema.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetAssetSchema.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetAssetSchema.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetAssetSchema.response.401.errors.source`; object, optional)
    - `pointer` (`GetAssetSchema.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetAssetSchema.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetAssetSchema.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetAssetSchema.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetAssetSchema.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetAssetSchema.response.401.messages.source`; object, optional)
    - `pointer` (`GetAssetSchema.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetAssetSchema.response.401.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 403

Forbidden: Insufficient permissions

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`GetAssetSchema.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetAssetSchema.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetAssetSchema.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetAssetSchema.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetAssetSchema.response.403.errors.source`; object, optional)
    - `pointer` (`GetAssetSchema.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetAssetSchema.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetAssetSchema.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetAssetSchema.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetAssetSchema.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetAssetSchema.response.403.messages.source`; object, optional)
    - `pointer` (`GetAssetSchema.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetAssetSchema.response.403.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 404

Not Found: Asset class not found

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`GetAssetSchema.response.404.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetAssetSchema.response.404.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetAssetSchema.response.404.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetAssetSchema.response.404.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetAssetSchema.response.404.errors.source`; object, optional)
    - `pointer` (`GetAssetSchema.response.404.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetAssetSchema.response.404.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetAssetSchema.response.404.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetAssetSchema.response.404.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetAssetSchema.response.404.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetAssetSchema.response.404.messages.source`; object, optional)
    - `pointer` (`GetAssetSchema.response.404.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetAssetSchema.response.404.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 429

Too Many Requests: the request was rate limited. Retry after the number of
seconds in the `Retry-After` header (always present; 1 when no more specific
delay is known).
Errors contain code 11024 (`posture.api.rate_limited`).

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

Headers:

- `Retry-After` (`GetAssetSchema.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`GetAssetSchema.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetAssetSchema.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetAssetSchema.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetAssetSchema.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetAssetSchema.response.429.errors.source`; object, optional)
    - `pointer` (`GetAssetSchema.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetAssetSchema.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetAssetSchema.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetAssetSchema.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetAssetSchema.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetAssetSchema.response.429.messages.source`; object, optional)
    - `pointer` (`GetAssetSchema.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetAssetSchema.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/asset-schemas/methods/get/index.md
