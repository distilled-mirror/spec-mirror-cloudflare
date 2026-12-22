---
title: "Create a custom finding type"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a custom finding type

Path: API Reference › Zero Trust › CASB › Finding Types

`POST /accounts/{account_id}/data-security/posture/finding_types`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/finding_types`

Create a new custom finding type with policy definition.

Accepted token permissions (at least one required): `CASB Write`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`CreateFindingType.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Request body

_Required._

- `applies_to_all_integrations` (`CreateFindingType.applies_to_all_integrations`; boolean, required) — When true, this finding type applies to every current and future integration of the vendor.
  - example: `true`
- `asset_class` (`CreateFindingType.asset_class`; string, required) — Asset class this finding type applies to (PascalCase, e.g. GoogleWorkspaceFile)
  - example: `"GoogleWorkspaceFile"`
- `asset_vendor` (`CreateFindingType.asset_vendor`; string, required) — Canonical vendor enum for the platform whose assets this finding type evaluates.
  - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"` · example: `"GOOGLE_WORKSPACE"`
- `description` (`CreateFindingType.description`; string, required) — Human-readable description of the finding type. Cannot be empty. Maximum 4096 characters.
  - maxLength: `4096` · example: `"Detects files shared with too many users"`
- `expression` (`CreateFindingType.expression`; string, required) — Rego expression body for the policy. `package cloudflare.casb.custom` and `import rego.v1` are added automatically. Do not include package or import declarations. This field cannot be changed after creation. Maximum 4096 characters.
  - maxLength: `4096` · example: `"default result := \"pass\"\n\nresult := \"fail\" if input.asset.publicLinkDisabled == false\n"`
- `name` (`CreateFindingType.name`; string, required) — Human-readable name for the finding type. Maximum 256 characters.
  - maxLength: `256` · example: `"Excessive File Sharing"`
- `severity` (`CreateFindingType.severity`; string, required) — Default severity used when no integration-specific severity override exists.
  - one of `"Critical"`, `"High"`, `"Medium"`, `"Low"` · example: `"High"`
- `integration_ids` (`CreateFindingType.integration_ids`; array of string, optional) — Required and non-empty when applies_to_all_integrations is false; omit when it is true.
  - format: `uuid` · example: `["550e8400-e29b-41d4-a716-446655440000"]`

## Example request

```json
{
  "applies_to_all_integrations": true,
  "asset_class": "GoogleWorkspaceFile",
  "asset_vendor": "string",
  "description": "Detects files shared with too many users",
  "expression": "default result := \"pass\"\n\nresult := \"fail\" if input.asset.publicLinkDisabled == false\n",
  "integration_ids": [
    "550e8400-e29b-41d4-a716-446655440000"
  ],
  "name": "Excessive File Sharing",
  "severity": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust casb finding-types create \
    --applies-to-all-integrations \
    --asset-class <asset-class> \
    --asset-vendor <asset-vendor> \
    --description <description> \
    --expression <expression> \
    --name <name> \
    --severity <severity>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/finding_types \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"applies_to_all_integrations":true,"asset_class":"GoogleWorkspaceFile","asset_vendor":"<asset_vendor>","description":"Detects files shared with too many users","expression":"default result := \"pass\"\n\nresult := \"fail\" if input.asset.publicLinkDisabled == false\n","name":"Excessive File Sharing","severity":"<severity>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const findingType = await client.zeroTrust.casb.posture.findingTypes.create({
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
  applies_to_all_integrations: true,
  asset_class: 'GoogleWorkspaceFile',
  asset_vendor: 'GOOGLE_WORKSPACE',
  description: 'Detects files shared with too many users',
  expression:
    'default result := "pass"\n\nresult := "fail" if input.asset.publicLinkDisabled == false\n',
  name: 'Excessive File Sharing',
  severity: 'High',
});

console.log(findingType.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
finding_type = client.zero_trust.casb.posture.finding_types.create(
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
    applies_to_all_integrations=True,
    asset_class="GoogleWorkspaceFile",
    asset_vendor="GOOGLE_WORKSPACE",
    description="Detects files shared with too many users",
    expression="default result := \"pass\"\n\nresult := \"fail\" if input.asset.publicLinkDisabled == false\n",
    name="Excessive File Sharing",
    severity="High",
)
print(finding_type.id)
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
  findingType, err := client.ZeroTrust.Casb.Posture.FindingTypes.New(context.TODO(), zero_trust.CasbPostureFindingTypeNewParams{
    AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
    AppliesToAllIntegrations: cloudflare.F(true),
    AssetClass: cloudflare.F("GoogleWorkspaceFile"),
    AssetVendor: cloudflare.F(zero_trust.CasbPostureFindingTypeNewParamsAssetVendorGoogleWorkspace),
    Description: cloudflare.F("Detects files shared with too many users"),
    Expression: cloudflare.F("default result := \"pass\"\n\nresult := \"fail\" if input.asset.publicLinkDisabled == false\n"),
    Name: cloudflare.F("Excessive File Sharing"),
    Severity: cloudflare.F(zero_trust.CasbPostureFindingTypeNewParamsSeverityHigh),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", findingType.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_casb_finding_type" "example_zero_trust_casb_finding_type" {
  account_id = "46148281d8a93d002ef242d8b0d5f9f6"
  applies_to_all_integrations = true
  asset_class = "GoogleWorkspaceFile"
  asset_vendor = "GOOGLE_WORKSPACE"
  description = "Detects files shared with too many users"
  expression = <<EOT
  default result := "pass"

  result := "fail" if input.asset.publicLinkDisabled == false

  EOT
  name = "Excessive File Sharing"
  severity = "High"
  integration_ids = ["550e8400-e29b-41d4-a716-446655440000"]
}

# Import an existing cloudflare_zero_trust_casb_finding_type:
# terraform import cloudflare_zero_trust_casb_finding_type.example '<account_id>/<finding_type_id>'
```

## Responses

### 201

Created: Finding type created successfully

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "applies_to_all_integrations": true,
    "asset_class": "GoogleWorkspaceFile",
    "asset_vendor": "string",
    "category": {
      "observation": "Issue",
      "product": "SaaS",
      "type": "Posture"
    },
    "created_at": "2024-01-15T10:30:00Z",
    "description": "This finding indicates that a file in your Slack workspace is publicly accessible.",
    "expression": "string",
    "id": "a20895dd-9c3b-43bd-a608-71c98c6c2d94",
    "integration_ids": [
      "550e8400-e29b-41d4-a716-446655440000"
    ],
    "match_count": 142,
    "name": "Slack File Publicly Accessible",
    "origin": "system",
    "quarantined": true,
    "severity": "string",
    "updated_at": "2024-01-15T10:30:00Z",
    "vendor": "Google Workspace",
    "version": 0
  }
}
```

- `errors` (`CreateFindingType.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.201.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.201.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.201.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.201.errors.source`; object, optional)
    - `pointer` (`CreateFindingType.response.201.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateFindingType.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.201.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.201.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.201.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.201.messages.source`; object, optional)
    - `pointer` (`CreateFindingType.response.201.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateFindingType.response.201.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`CreateFindingType.response.201.result`; object, optional) — Basic finding type information.
  - `applies_to_all_integrations` (`CreateFindingType.response.201.result.applies_to_all_integrations`; boolean, required) — Whether this finding type applies to every current and future integration of the vendor.
  - `asset_class` (`CreateFindingType.response.201.result.asset_class`; string, required) — Asset class the finding type's policy evaluates.
    - example: `"GoogleWorkspaceFile"`
  - `asset_vendor` (`CreateFindingType.response.201.result.asset_vendor`; string, required) — Canonical vendor enum value.
    - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"` · example: `"GOOGLE_WORKSPACE"`
  - `category` (`CreateFindingType.response.201.result.category`; object, required) — Category information for a finding.
    - example: `{"observation":"Issue","product":"SaaS","type":"Posture"}`
    - `observation` (`CreateFindingType.response.201.result.category.observation`; string, required) — The type of the observation.
      - one of `"Issue"`, `"Insight"`, `"Activity"` · example: `"Issue"`
    - `product` (`CreateFindingType.response.201.result.category.product`; string, required) — The product category.
      - one of `"SaaS"`, `"Cloud"` · example: `"SaaS"`
    - `type` (`CreateFindingType.response.201.result.category.type`; string, required) — The type of the finding category.
      - one of `"Content"`, `"Posture"` · example: `"Content"`
  - `created_at` (`CreateFindingType.response.201.result.created_at`; string, required) — Timestamp when the finding type was created.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `description` (`CreateFindingType.response.201.result.description`; string, required, nullable) — Detailed description of the finding.
    - example: `"This finding indicates that a file in your Slack workspace is publicly accessible."`
  - `expression` (`CreateFindingType.response.201.result.expression`; string, required) — Rego expression backing this finding type. For custom finding types, generated package and import declarations are omitted. System expressions are returned unchanged.
  - `id` (`CreateFindingType.response.201.result.id`; string, required) — The unique identifier of the finding.
    - format: `uuid` · example: `"a20895dd-9c3b-43bd-a608-71c98c6c2d94"`
  - `name` (`CreateFindingType.response.201.result.name`; string, required) — The name of the finding.
    - example: `"Slack File Publicly Accessible"`
  - `origin` (`CreateFindingType.response.201.result.origin`; string, required) — Whether the finding type is system-managed or customer-created.
    - one of `"system"`, `"custom"`
  - `severity` (`CreateFindingType.response.201.result.severity`; string, required) — Default severity used when no integration-specific severity override exists.
    - one of `"Critical"`, `"High"`, `"Medium"`, `"Low"` · example: `"High"`
  - `updated_at` (`CreateFindingType.response.201.result.updated_at`; string, required) — Timestamp when the finding type was last updated.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `vendor` (`CreateFindingType.response.201.result.vendor`; string, required) — The SaaS/Cloud vendor of the platform with which the finding is associated.
    - example: `"Google Workspace"`
  - `version` (`CreateFindingType.response.201.result.version`; integer, required) — Current version of the finding type. Incremented on each update.
    - format: `uint32`
  - `integration_ids` (`CreateFindingType.response.201.result.integration_ids`; array of string, optional) — Integrations this finding type applies to when applies_to_all_integrations is false.
    - format: `uuid` · example: `["550e8400-e29b-41d4-a716-446655440000"]`
  - `match_count` (`CreateFindingType.response.201.result.match_count`; integer, optional) — Number of currently active finding instances across the account's integrations. Zero when none have been detected.
    - format: `int64` · example: `142`
  - `quarantined` (`CreateFindingType.response.201.result.quarantined`; boolean, optional) — Whether evaluation of this finding type is suspended by an operator. Present only when true.

### 400

Bad Request: Invalid request parameters

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`CreateFindingType.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.400.errors.source`; object, optional)
    - `pointer` (`CreateFindingType.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateFindingType.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.400.messages.source`; object, optional)
    - `pointer` (`CreateFindingType.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateFindingType.response.400.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`CreateFindingType.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.401.errors.source`; object, optional)
    - `pointer` (`CreateFindingType.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateFindingType.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.401.messages.source`; object, optional)
    - `pointer` (`CreateFindingType.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateFindingType.response.401.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`CreateFindingType.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.403.errors.source`; object, optional)
    - `pointer` (`CreateFindingType.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateFindingType.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.403.messages.source`; object, optional)
    - `pointer` (`CreateFindingType.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateFindingType.response.403.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 409

Conflict: Finding type with this name already exists

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`CreateFindingType.response.409.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.409.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.409.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.409.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.409.errors.source`; object, optional)
    - `pointer` (`CreateFindingType.response.409.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateFindingType.response.409.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.409.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.409.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.409.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.409.messages.source`; object, optional)
    - `pointer` (`CreateFindingType.response.409.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateFindingType.response.409.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 422

Unprocessable Entity: the account's custom finding type limit is reached, or the finding type would exceed the per-integration limit for one of its integrations

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`CreateFindingType.response.422.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.422.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.422.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.422.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.422.errors.source`; object, optional)
    - `pointer` (`CreateFindingType.response.422.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateFindingType.response.422.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.422.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.422.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.422.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.422.messages.source`; object, optional)
    - `pointer` (`CreateFindingType.response.422.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateFindingType.response.422.success`; boolean, required) — Indicates the request failed.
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

- `Retry-After` (`CreateFindingType.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`CreateFindingType.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.429.errors.source`; object, optional)
    - `pointer` (`CreateFindingType.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateFindingType.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.429.messages.source`; object, optional)
    - `pointer` (`CreateFindingType.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateFindingType.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`

### 500

Internal Server Error

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`CreateFindingType.response.500.errors`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.500.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.500.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.500.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.500.errors.source`; object, optional)
    - `pointer` (`CreateFindingType.response.500.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`CreateFindingType.response.500.messages`; array of object, required)
  - example: `[]`
  - `code` (`CreateFindingType.response.500.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`CreateFindingType.response.500.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`CreateFindingType.response.500.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`CreateFindingType.response.500.messages.source`; object, optional)
    - `pointer` (`CreateFindingType.response.500.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`CreateFindingType.response.500.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/finding-types/methods/create/index.md
