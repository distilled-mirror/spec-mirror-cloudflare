---
title: "Update a custom finding type"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a custom finding type

Path: API Reference › Zero Trust › CASB › Finding Types

`PUT /accounts/{account_id}/data-security/posture/finding_types/{finding_type_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/finding_types/{finding_type_id}`

Update an existing custom finding type.

**Immutable fields**: asset_vendor, asset_class, expression, and category cannot be changed after creation.

**Security**: Only custom finding types (not system-managed) can be updated.

Accepted token permissions (at least one required): `CASB Write`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`UpdateFindingType.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`
- `finding_type_id` (`UpdateFindingType.path.finding_type_id`; string, required) — A UUID string identifying the finding type.
  - format: `uuid`

## Request body

_Required._

- `applies_to_all_integrations` (`UpdateFindingType.applies_to_all_integrations`; boolean, required) — When true, this finding type applies to every current and future integration of the vendor.
  - example: `true`
- `description` (`UpdateFindingType.description`; string, optional) — Optional description of the finding type. Cannot be empty if provided. Maximum 4096 characters.
  - maxLength: `4096` · example: `"Detects files shared with too many users"`
- `integration_ids` (`UpdateFindingType.integration_ids`; array of string, optional) — Required and non-empty when applies_to_all_integrations is false; omit when it is true.
  - format: `uuid` · example: `["550e8400-e29b-41d4-a716-446655440000"]`
- `name` (`UpdateFindingType.name`; string, optional) — Human-readable name for the finding type. Cannot be empty if provided. Maximum 256 characters.
  - maxLength: `256` · example: `"Excessive File Sharing"`
- `severity` (`UpdateFindingType.severity`; string, optional) — Default severity used when no integration-specific severity override exists. Changing it reclassifies existing and future findings that do not have an override.
  - one of `"Critical"`, `"High"`, `"Medium"`, `"Low"` · example: `"High"`

## Example request

```json
{
  "applies_to_all_integrations": true,
  "description": "Detects files shared with too many users",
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
cf zero-trust casb finding-types update <finding-type-id> \
    --applies-to-all-integrations
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/finding_types/$FINDING_TYPE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"applies_to_all_integrations":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const findingType = await client.zeroTrust.casb.posture.findingTypes.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: '46148281d8a93d002ef242d8b0d5f9f6', applies_to_all_integrations: true },
);

console.log(findingType.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
finding_type = client.zero_trust.casb.posture.finding_types.update(
    finding_type_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
    applies_to_all_integrations=True,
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
  findingType, err := client.ZeroTrust.Casb.Posture.FindingTypes.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CasbPostureFindingTypeUpdateParams{
      AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
      AppliesToAllIntegrations: cloudflare.F(true),
    },
  )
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

### 200

OK: Finding type updated successfully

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

- `errors` (`UpdateFindingType.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.200.errors.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdateFindingType.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.200.messages.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdateFindingType.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`UpdateFindingType.response.200.result`; object, optional) — Basic finding type information.
  - `applies_to_all_integrations` (`UpdateFindingType.response.200.result.applies_to_all_integrations`; boolean, required) — Whether this finding type applies to every current and future integration of the vendor.
  - `asset_class` (`UpdateFindingType.response.200.result.asset_class`; string, required) — Asset class the finding type's policy evaluates.
    - example: `"GoogleWorkspaceFile"`
  - `asset_vendor` (`UpdateFindingType.response.200.result.asset_vendor`; string, required) — Canonical vendor enum value.
    - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"` · example: `"GOOGLE_WORKSPACE"`
  - `category` (`UpdateFindingType.response.200.result.category`; object, required) — Category information for a finding.
    - example: `{"observation":"Issue","product":"SaaS","type":"Posture"}`
    - `observation` (`UpdateFindingType.response.200.result.category.observation`; string, required) — The type of the observation.
      - one of `"Issue"`, `"Insight"`, `"Activity"` · example: `"Issue"`
    - `product` (`UpdateFindingType.response.200.result.category.product`; string, required) — The product category.
      - one of `"SaaS"`, `"Cloud"` · example: `"SaaS"`
    - `type` (`UpdateFindingType.response.200.result.category.type`; string, required) — The type of the finding category.
      - one of `"Content"`, `"Posture"` · example: `"Content"`
  - `created_at` (`UpdateFindingType.response.200.result.created_at`; string, required) — Timestamp when the finding type was created.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `description` (`UpdateFindingType.response.200.result.description`; string, required, nullable) — Detailed description of the finding.
    - example: `"This finding indicates that a file in your Slack workspace is publicly accessible."`
  - `expression` (`UpdateFindingType.response.200.result.expression`; string, required) — Rego expression backing this finding type. For custom finding types, generated package and import declarations are omitted. System expressions are returned unchanged.
  - `id` (`UpdateFindingType.response.200.result.id`; string, required) — The unique identifier of the finding.
    - format: `uuid` · example: `"a20895dd-9c3b-43bd-a608-71c98c6c2d94"`
  - `name` (`UpdateFindingType.response.200.result.name`; string, required) — The name of the finding.
    - example: `"Slack File Publicly Accessible"`
  - `origin` (`UpdateFindingType.response.200.result.origin`; string, required) — Whether the finding type is system-managed or customer-created.
    - one of `"system"`, `"custom"`
  - `severity` (`UpdateFindingType.response.200.result.severity`; string, required) — Default severity used when no integration-specific severity override exists.
    - one of `"Critical"`, `"High"`, `"Medium"`, `"Low"` · example: `"High"`
  - `updated_at` (`UpdateFindingType.response.200.result.updated_at`; string, required) — Timestamp when the finding type was last updated.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `vendor` (`UpdateFindingType.response.200.result.vendor`; string, required) — The SaaS/Cloud vendor of the platform with which the finding is associated.
    - example: `"Google Workspace"`
  - `version` (`UpdateFindingType.response.200.result.version`; integer, required) — Current version of the finding type. Incremented on each update.
    - format: `uint32`
  - `integration_ids` (`UpdateFindingType.response.200.result.integration_ids`; array of string, optional) — Integrations this finding type applies to when applies_to_all_integrations is false.
    - format: `uuid` · example: `["550e8400-e29b-41d4-a716-446655440000"]`
  - `match_count` (`UpdateFindingType.response.200.result.match_count`; integer, optional) — Number of currently active finding instances across the account's integrations. Zero when none have been detected.
    - format: `int64` · example: `142`
  - `quarantined` (`UpdateFindingType.response.200.result.quarantined`; boolean, optional) — Whether evaluation of this finding type is suspended by an operator. Present only when true.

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

- `errors` (`UpdateFindingType.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.400.errors.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdateFindingType.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.400.messages.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdateFindingType.response.400.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`UpdateFindingType.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.401.errors.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdateFindingType.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.401.messages.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdateFindingType.response.401.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 403

Forbidden: Cannot modify system-managed finding types

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`UpdateFindingType.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.403.errors.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdateFindingType.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.403.messages.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdateFindingType.response.403.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 404

Not Found: Finding type not found

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`UpdateFindingType.response.404.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.404.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.404.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.404.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.404.errors.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.404.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdateFindingType.response.404.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.404.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.404.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.404.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.404.messages.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.404.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdateFindingType.response.404.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 409

Conflict: Version mismatch (optimistic locking)

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`UpdateFindingType.response.409.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.409.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.409.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.409.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.409.errors.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.409.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdateFindingType.response.409.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.409.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.409.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.409.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.409.messages.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.409.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdateFindingType.response.409.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 422

Unprocessable Entity: widening this finding type's integration scope would exceed the per-integration limit for one of the affected integrations

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`UpdateFindingType.response.422.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.422.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.422.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.422.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.422.errors.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.422.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdateFindingType.response.422.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.422.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.422.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.422.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.422.messages.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.422.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdateFindingType.response.422.success`; boolean, required) — Indicates the request failed.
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

- `Retry-After` (`UpdateFindingType.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`UpdateFindingType.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.429.errors.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdateFindingType.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.429.messages.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdateFindingType.response.429.success`; boolean, required) — Whether the API call was successful.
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

- `errors` (`UpdateFindingType.response.500.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.500.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.500.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.500.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.500.errors.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.500.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdateFindingType.response.500.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdateFindingType.response.500.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdateFindingType.response.500.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdateFindingType.response.500.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdateFindingType.response.500.messages.source`; object, optional)
    - `pointer` (`UpdateFindingType.response.500.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdateFindingType.response.500.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/finding-types/methods/update/index.md
