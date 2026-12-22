---
title: "Validate a custom finding type"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Validate a custom finding type

Path: API Reference › Zero Trust › CASB › Finding Types

`POST /accounts/{account_id}/data-security/posture/finding_types/validate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/finding_types/validate`

Check a candidate custom finding type without creating it, so problems can
be corrected before publishing. The request body is the same shape as
`CreateFindingType`, and the candidate is checked against the same rules, so
a valid result means the definition itself is sound. It is not a reservation:
a create can still be rejected for a reason that does not belong to the
definition, such as the account already holding the maximum number of custom
finding types.

A candidate that fails validation is still a **200** with
`result.valid: false` and one entry in `result.errors` per problem — that is
the answer this endpoint exists to give. `4xx` is reserved for a request
that could not be processed at all, such as a body that will not parse.

Accepted token permissions (at least one required): `CASB Write`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ValidateFindingType.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Request body

_Required._

- `applies_to_all_integrations` (`ValidateFindingType.applies_to_all_integrations`; boolean, required) — When true, this finding type applies to every current and future integration of the vendor.
  - example: `true`
- `asset_class` (`ValidateFindingType.asset_class`; string, required) — Asset class this finding type applies to (PascalCase, e.g. GoogleWorkspaceFile)
  - example: `"GoogleWorkspaceFile"`
- `asset_vendor` (`ValidateFindingType.asset_vendor`; string, required) — Canonical vendor enum for the platform whose assets this finding type evaluates.
  - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"` · example: `"GOOGLE_WORKSPACE"`
- `description` (`ValidateFindingType.description`; string, required) — Human-readable description of the finding type. Cannot be empty. Maximum 4096 characters.
  - maxLength: `4096` · example: `"Detects files shared with too many users"`
- `expression` (`ValidateFindingType.expression`; string, required) — Rego expression body for the policy. `package cloudflare.casb.custom` and `import rego.v1` are added automatically. Do not include package or import declarations. This field cannot be changed after creation. Maximum 4096 characters.
  - maxLength: `4096` · example: `"default result := \"pass\"\n\nresult := \"fail\" if input.asset.publicLinkDisabled == false\n"`
- `name` (`ValidateFindingType.name`; string, required) — Human-readable name for the finding type. Maximum 256 characters.
  - maxLength: `256` · example: `"Excessive File Sharing"`
- `severity` (`ValidateFindingType.severity`; string, required) — Default severity used when no integration-specific severity override exists.
  - one of `"Critical"`, `"High"`, `"Medium"`, `"Low"` · example: `"High"`
- `integration_ids` (`ValidateFindingType.integration_ids`; array of string, optional) — Required and non-empty when applies_to_all_integrations is false; omit when it is true.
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
cf zero-trust casb finding-types validate \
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
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/finding_types/validate \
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

const response = await client.zeroTrust.casb.posture.findingTypes.validate({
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

console.log(response.valid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.casb.posture.finding_types.validate(
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
    applies_to_all_integrations=True,
    asset_class="GoogleWorkspaceFile",
    asset_vendor="GOOGLE_WORKSPACE",
    description="Detects files shared with too many users",
    expression="default result := \"pass\"\n\nresult := \"fail\" if input.asset.publicLinkDisabled == false\n",
    name="Excessive File Sharing",
    severity="High",
)
print(response.valid)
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
  response, err := client.ZeroTrust.Casb.Posture.FindingTypes.Validate(context.TODO(), zero_trust.CasbPostureFindingTypeValidateParams{
    AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
    AppliesToAllIntegrations: cloudflare.F(true),
    AssetClass: cloudflare.F("GoogleWorkspaceFile"),
    AssetVendor: cloudflare.F(zero_trust.CasbPostureFindingTypeValidateParamsAssetVendorGoogleWorkspace),
    Description: cloudflare.F("Detects files shared with too many users"),
    Expression: cloudflare.F("default result := \"pass\"\n\nresult := \"fail\" if input.asset.publicLinkDisabled == false\n"),
    Name: cloudflare.F("Excessive File Sharing"),
    Severity: cloudflare.F(zero_trust.CasbPostureFindingTypeValidateParamsSeverityHigh),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Valid)
}

```

## Responses

### 200

OK: Validation completed, whether or not the candidate is valid

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "errors": [
      {
        "code": "REGO_COMPILE_ERROR",
        "column": 14,
        "detail": "\"result\" must be the string \"pass\" or \"fail\"",
        "field": "expression",
        "line": 3,
        "message": "REGO_COMPILE_ERROR: undefined ref: input.asset.definitely_not_a_field (line 3, col 14)"
      }
    ],
    "valid": true
  }
}
```

- `errors` (`ValidateFindingType.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ValidateFindingType.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ValidateFindingType.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ValidateFindingType.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ValidateFindingType.response.200.errors.source`; object, optional)
    - `pointer` (`ValidateFindingType.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ValidateFindingType.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ValidateFindingType.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ValidateFindingType.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ValidateFindingType.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ValidateFindingType.response.200.messages.source`; object, optional)
    - `pointer` (`ValidateFindingType.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ValidateFindingType.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`ValidateFindingType.response.200.result`; object, optional)
  - `errors` (`ValidateFindingType.response.200.result.errors`; array of object, required) — Every problem found with the candidate, so all of them can be surfaced at once. Empty when `valid` is true. Problems without a location come first, followed by located problems ordered by `line`, then `column`.
    - `detail` (`ValidateFindingType.response.200.result.errors.detail`; string, required) — Description of the problem.
      - example: `"\"result\" must be the string \"pass\" or \"fail\""`
    - `message` (`ValidateFindingType.response.200.result.errors.message`; string, required, deprecated) — Deprecated: use `detail`.
      - example: `"REGO_COMPILE_ERROR: undefined ref: input.asset.definitely_not_a_field (line 3, col 14)"`
    - `code` (`ValidateFindingType.response.200.result.errors.code`; string, optional) — Machine-readable identifier for the class of problem, when one is available. Omitted otherwise.
      - example: `"REGO_COMPILE_ERROR"`
    - `column` (`ValidateFindingType.response.200.result.errors.column`; integer, optional) — 1-based column on `line`. Omitted when the problem could not be located in the submitted source.
      - example: `14`
    - `field` (`ValidateFindingType.response.200.result.errors.field`; string, optional) — Request field the problem belongs to, matching the property names of `ValidateFindingTypeRequest`. Array properties are reported per entry with a zero-based index, for example `integration_ids[0]`. Empty when the problem cannot be attributed to a single submitted field.
      - example: `"expression"`
    - `line` (`ValidateFindingType.response.200.result.errors.line`; integer, optional) — 1-based line in `expression` where the problem was found. Omitted when the problem could not be located in the submitted source.
      - example: `3`
  - `valid` (`ValidateFindingType.response.200.result.valid`; boolean, required) — Whether the candidate finding type would be accepted as-is.

### 400

Bad Request: Request body could not be parsed

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`ValidateFindingType.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`ValidateFindingType.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ValidateFindingType.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ValidateFindingType.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ValidateFindingType.response.400.errors.source`; object, optional)
    - `pointer` (`ValidateFindingType.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ValidateFindingType.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`ValidateFindingType.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ValidateFindingType.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ValidateFindingType.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ValidateFindingType.response.400.messages.source`; object, optional)
    - `pointer` (`ValidateFindingType.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ValidateFindingType.response.400.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`ValidateFindingType.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`ValidateFindingType.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ValidateFindingType.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ValidateFindingType.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ValidateFindingType.response.401.errors.source`; object, optional)
    - `pointer` (`ValidateFindingType.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ValidateFindingType.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`ValidateFindingType.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ValidateFindingType.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ValidateFindingType.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ValidateFindingType.response.401.messages.source`; object, optional)
    - `pointer` (`ValidateFindingType.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ValidateFindingType.response.401.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 403

Forbidden: Insufficient permissions to validate finding types

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`ValidateFindingType.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`ValidateFindingType.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ValidateFindingType.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ValidateFindingType.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ValidateFindingType.response.403.errors.source`; object, optional)
    - `pointer` (`ValidateFindingType.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ValidateFindingType.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`ValidateFindingType.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ValidateFindingType.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ValidateFindingType.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ValidateFindingType.response.403.messages.source`; object, optional)
    - `pointer` (`ValidateFindingType.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ValidateFindingType.response.403.success`; boolean, required) — Indicates the request failed.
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

- `Retry-After` (`ValidateFindingType.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`ValidateFindingType.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`ValidateFindingType.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ValidateFindingType.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ValidateFindingType.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ValidateFindingType.response.429.errors.source`; object, optional)
    - `pointer` (`ValidateFindingType.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ValidateFindingType.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`ValidateFindingType.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ValidateFindingType.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ValidateFindingType.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ValidateFindingType.response.429.messages.source`; object, optional)
    - `pointer` (`ValidateFindingType.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ValidateFindingType.response.429.success`; boolean, required) — Whether the API call was successful.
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

- `errors` (`ValidateFindingType.response.500.errors`; array of object, required)
  - example: `[]`
  - `code` (`ValidateFindingType.response.500.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ValidateFindingType.response.500.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ValidateFindingType.response.500.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ValidateFindingType.response.500.errors.source`; object, optional)
    - `pointer` (`ValidateFindingType.response.500.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ValidateFindingType.response.500.messages`; array of object, required)
  - example: `[]`
  - `code` (`ValidateFindingType.response.500.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ValidateFindingType.response.500.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ValidateFindingType.response.500.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ValidateFindingType.response.500.messages.source`; object, optional)
    - `pointer` (`ValidateFindingType.response.500.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ValidateFindingType.response.500.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/finding-types/methods/validate/index.md
