---
title: "Get finding by ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get finding by ID

Path: API Reference › Zero Trust › CASB › Finding Types

`GET /accounts/{account_id}/data-security/posture/finding_types/{finding_type_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/finding_types/{finding_type_id}`

Retrieve a specific finding type by its unique identifier.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`GetFindingType.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`
- `finding_type_id` (`GetFindingType.path.finding_type_id`; string, required) — A UUID string identifying the finding type.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust casb finding-types get <finding-type-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/finding_types/$FINDING_TYPE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const findingType = await client.zeroTrust.casb.posture.findingTypes.get(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: '46148281d8a93d002ef242d8b0d5f9f6' },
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
finding_type = client.zero_trust.casb.posture.finding_types.get(
    finding_type_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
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
  findingType, err := client.ZeroTrust.Casb.Posture.FindingTypes.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CasbPostureFindingTypeGetParams{
      AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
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

data "cloudflare_zero_trust_casb_finding_type" "example_zero_trust_casb_finding_type" {
  account_id = "46148281d8a93d002ef242d8b0d5f9f6"
  finding_type_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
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

- `errors` (`GetFindingType.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetFindingType.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFindingType.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFindingType.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFindingType.response.200.errors.source`; object, optional)
    - `pointer` (`GetFindingType.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetFindingType.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetFindingType.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFindingType.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFindingType.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFindingType.response.200.messages.source`; object, optional)
    - `pointer` (`GetFindingType.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetFindingType.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`GetFindingType.response.200.result`; object, optional) — Basic finding type information.
  - `category` (`GetFindingType.response.200.result.category`; object, required) — Category information for a finding.
    - example: `{"observation":"Issue","product":"SaaS","type":"Posture"}`
    - `observation` (`GetFindingType.response.200.result.category.observation`; string, required) — The type of the observation.
      - one of `"Issue"`, `"Insight"`, `"Activity"` · example: `"Issue"`
    - `product` (`GetFindingType.response.200.result.category.product`; string, required) — The product category.
      - one of `"SaaS"`, `"Cloud"` · example: `"SaaS"`
    - `type` (`GetFindingType.response.200.result.category.type`; string, required) — The type of the finding category.
      - one of `"Content"`, `"Posture"` · example: `"Content"`
  - `id` (`GetFindingType.response.200.result.id`; string, required) — The unique identifier of the finding.
    - format: `uuid` · example: `"a20895dd-9c3b-43bd-a608-71c98c6c2d94"`
  - `name` (`GetFindingType.response.200.result.name`; string, required) — The name of the finding.
    - example: `"Slack File Publicly Accessible"`
  - `severity` (`GetFindingType.response.200.result.severity`; string, required) — Default severity used when no integration-specific severity override exists.
    - one of `"Critical"`, `"High"`, `"Medium"`, `"Low"` · example: `"High"`
  - `vendor` (`GetFindingType.response.200.result.vendor`; string, required) — The SaaS/Cloud vendor of the platform with which the finding is associated.
    - example: `"Google Workspace"`
  - `applies_to_all_integrations` (`GetFindingType.response.200.result.applies_to_all_integrations`; boolean, optional) — Whether this finding type applies to every current and future integration of the vendor.
  - `asset_class` (`GetFindingType.response.200.result.asset_class`; string, optional) — Asset class the finding type's policy evaluates.
    - example: `"GoogleWorkspaceFile"`
  - `asset_vendor` (`GetFindingType.response.200.result.asset_vendor`; string, optional) — Canonical vendor enum value.
    - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"` · example: `"GOOGLE_WORKSPACE"`
  - `created_at` (`GetFindingType.response.200.result.created_at`; string, optional) — Timestamp when the finding type was created.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `description` (`GetFindingType.response.200.result.description`; string, optional, nullable) — Detailed description of the finding.
    - example: `"This finding indicates that a file in your Slack workspace is publicly accessible."`
  - `expression` (`GetFindingType.response.200.result.expression`; string, optional) — Rego expression backing this finding type. For custom finding types, generated package and import declarations are omitted. System expressions are returned unchanged.
  - `integration_ids` (`GetFindingType.response.200.result.integration_ids`; array of string, optional) — Integrations this finding type applies to when applies_to_all_integrations is false.
    - format: `uuid` · example: `["550e8400-e29b-41d4-a716-446655440000"]`
  - `match_count` (`GetFindingType.response.200.result.match_count`; integer, optional) — Number of currently active finding instances across the account's integrations. Zero when none have been detected.
    - format: `int64` · example: `142`
  - `origin` (`GetFindingType.response.200.result.origin`; string, optional) — Whether the finding type is system-managed or customer-created.
    - one of `"system"`, `"custom"`
  - `quarantined` (`GetFindingType.response.200.result.quarantined`; boolean, optional) — Whether evaluation of this finding type is suspended by an operator. Present only when true.
  - `updated_at` (`GetFindingType.response.200.result.updated_at`; string, optional) — Timestamp when the finding type was last updated.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `version` (`GetFindingType.response.200.result.version`; integer, optional) — Current version of the finding type. Incremented on each update.
    - format: `uint32`

### 400

Bad Request: Invalid request parameters

### 404

Not Found: Finding type not found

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

- `Retry-After` (`GetFindingType.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`GetFindingType.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetFindingType.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFindingType.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFindingType.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFindingType.response.429.errors.source`; object, optional)
    - `pointer` (`GetFindingType.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetFindingType.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetFindingType.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFindingType.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFindingType.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFindingType.response.429.messages.source`; object, optional)
    - `pointer` (`GetFindingType.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetFindingType.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/finding-types/methods/get/index.md
