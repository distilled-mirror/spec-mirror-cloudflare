---
title: "List asset schemas"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List asset schemas

Path: API Reference › Zero Trust › CASB › Asset Schemas

`GET /accounts/{account_id}/data-security/posture/asset_schemas`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/asset_schemas`

Returns the catalog of asset classes available when authoring custom
findings, grouped by vendor. Optionally filter to a single vendor with
the `vendor` query parameter.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListAssetSchemas.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Query parameters

- `vendor` (`ListAssetSchemas.query.vendor`; string, optional) — Restrict the result to a single vendor. Unknown values return 400.
  - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"WORKDAY"`, `"ZOOM"` · example: `"GOOGLE_WORKSPACE"`

## Code samples

### cf CLI

```cf
cf zero-trust casb asset-schemas list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/asset_schemas \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const assetSchemaListResponse of client.zeroTrust.casb.posture.assetSchemas.list({
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
})) {
  console.log(assetSchemaListResponse.asset_classes);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.casb.posture.asset_schemas.list(
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
)
page = page.result[0]
print(page.asset_classes)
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
  page, err := client.ZeroTrust.Casb.Posture.AssetSchemas.List(context.TODO(), zero_trust.CasbPostureAssetSchemaListParams{
    AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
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
  "result": [
    {
      "asset_classes": [
        {
          "asset_class": "AnthropicApiKey",
          "origin": "system"
        },
        {
          "asset_class": "AnthropicUser",
          "origin": "system"
        },
        {
          "asset_class": "AnthropicWorkspace",
          "origin": "system"
        }
      ],
      "vendor": "ANTHROPIC"
    },
    {
      "asset_classes": [
        {
          "asset_class": "GitHubOrganization",
          "origin": "system"
        },
        {
          "asset_class": "GitHubRepository",
          "origin": "system"
        },
        {
          "asset_class": "GitHubUser",
          "origin": "system"
        }
      ],
      "vendor": "GITHUB"
    }
  ],
  "success": true
}
```

- `errors` (`ListAssetSchemas.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemas.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemas.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemas.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemas.response.200.errors.source`; object, optional)
    - `pointer` (`ListAssetSchemas.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListAssetSchemas.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemas.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemas.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemas.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemas.response.200.messages.source`; object, optional)
    - `pointer` (`ListAssetSchemas.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListAssetSchemas.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`ListAssetSchemas.response.200.result`; array of object, optional) — Asset classes grouped by vendor, sorted by vendor enum.
  - `asset_classes` (`ListAssetSchemas.response.200.result.asset_classes`; array of object, required) — Asset classes belonging to this vendor, sorted by asset_class.
    - `asset_class` (`ListAssetSchemas.response.200.result.asset_classes.asset_class`; string, required) — Asset class identifier (PascalCase), e.g. AnthropicUser.
      - example: `"AnthropicUser"`
    - `origin` (`ListAssetSchemas.response.200.result.asset_classes.origin`; string, required) — Who defines the asset class: `system` for built-in asset classes, `cloudflare` for asset types provided by Cloudflare, and `custom` for the account's own asset types.
      - one of `"system"`, `"cloudflare"`, `"custom"` · example: `"system"`
    - `display_name` (`ListAssetSchemas.response.200.result.asset_classes.display_name`; string, optional) — Human-readable name. Present for `cloudflare` and `custom` asset types.
      - example: `"Custom file"`
    - `id` (`ListAssetSchemas.response.200.result.asset_classes.id`; string, optional) — Unique identifier. Present for `cloudflare` and `custom` asset types.
      - format: `uuid` · example: `"3f1c2d6e-8b4a-4f7e-9c1d-2a5b6c7d8e9f"`
    - `version` (`ListAssetSchemas.response.200.result.asset_classes.version`; integer, optional) — Current version. Present for `cloudflare` and `custom` asset types.
      - format: `int64` · example: `3`
  - `vendor` (`ListAssetSchemas.response.200.result.vendor`; string, required) — Canonical vendor enum value, e.g. GOOGLE_WORKSPACE.
    - example: `"ANTHROPIC"`

### 400

Bad Request: Invalid vendor parameter

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`ListAssetSchemas.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemas.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemas.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemas.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemas.response.400.errors.source`; object, optional)
    - `pointer` (`ListAssetSchemas.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListAssetSchemas.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemas.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemas.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemas.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemas.response.400.messages.source`; object, optional)
    - `pointer` (`ListAssetSchemas.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListAssetSchemas.response.400.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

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

- `errors` (`ListAssetSchemas.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemas.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemas.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemas.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemas.response.401.errors.source`; object, optional)
    - `pointer` (`ListAssetSchemas.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListAssetSchemas.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemas.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemas.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemas.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemas.response.401.messages.source`; object, optional)
    - `pointer` (`ListAssetSchemas.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListAssetSchemas.response.401.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`ListAssetSchemas.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemas.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemas.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemas.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemas.response.403.errors.source`; object, optional)
    - `pointer` (`ListAssetSchemas.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListAssetSchemas.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemas.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemas.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemas.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemas.response.403.messages.source`; object, optional)
    - `pointer` (`ListAssetSchemas.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListAssetSchemas.response.403.success`; boolean, required) — Indicates the request failed.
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

- `Retry-After` (`ListAssetSchemas.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`ListAssetSchemas.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemas.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemas.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemas.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemas.response.429.errors.source`; object, optional)
    - `pointer` (`ListAssetSchemas.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListAssetSchemas.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemas.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemas.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemas.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemas.response.429.messages.source`; object, optional)
    - `pointer` (`ListAssetSchemas.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListAssetSchemas.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/asset-schemas/methods/list/index.md
