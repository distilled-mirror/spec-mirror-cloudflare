---
title: "Delete a custom finding type"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a custom finding type

Path: API Reference › Zero Trust › CASB › Finding Types

`DELETE /accounts/{account_id}/data-security/posture/finding_types/{finding_type_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/finding_types/{finding_type_id}`

Delete an existing custom finding type.

**Security**: Only custom finding types (not system-managed) can be deleted.

Accepted token permissions (at least one required): `CASB Write`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`DeleteFindingType.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`
- `finding_type_id` (`DeleteFindingType.path.finding_type_id`; string, required) — A UUID string identifying the finding type.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust casb finding-types delete <finding-type-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/finding_types/$FINDING_TYPE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.zeroTrust.casb.posture.findingTypes.delete('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
});
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.zero_trust.casb.posture.finding_types.delete(
    finding_type_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.ZeroTrust.Casb.Posture.FindingTypes.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CasbPostureFindingTypeDeleteParams{
      AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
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

### 204

No Content: Finding type successfully deleted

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

- `errors` (`DeleteFindingType.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`DeleteFindingType.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteFindingType.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteFindingType.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteFindingType.response.400.errors.source`; object, optional)
    - `pointer` (`DeleteFindingType.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`DeleteFindingType.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`DeleteFindingType.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteFindingType.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteFindingType.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteFindingType.response.400.messages.source`; object, optional)
    - `pointer` (`DeleteFindingType.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`DeleteFindingType.response.400.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`DeleteFindingType.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`DeleteFindingType.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteFindingType.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteFindingType.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteFindingType.response.401.errors.source`; object, optional)
    - `pointer` (`DeleteFindingType.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`DeleteFindingType.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`DeleteFindingType.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteFindingType.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteFindingType.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteFindingType.response.401.messages.source`; object, optional)
    - `pointer` (`DeleteFindingType.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`DeleteFindingType.response.401.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 403

Forbidden: Cannot delete system-managed finding types

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`DeleteFindingType.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`DeleteFindingType.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteFindingType.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteFindingType.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteFindingType.response.403.errors.source`; object, optional)
    - `pointer` (`DeleteFindingType.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`DeleteFindingType.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`DeleteFindingType.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteFindingType.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteFindingType.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteFindingType.response.403.messages.source`; object, optional)
    - `pointer` (`DeleteFindingType.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`DeleteFindingType.response.403.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 409

Conflict: Finding type is referenced by one or more policies and cannot be deleted, or was modified concurrently

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`DeleteFindingType.response.409.errors`; array of object, required)
  - example: `[]`
  - `code` (`DeleteFindingType.response.409.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteFindingType.response.409.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteFindingType.response.409.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteFindingType.response.409.errors.source`; object, optional)
    - `pointer` (`DeleteFindingType.response.409.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`DeleteFindingType.response.409.messages`; array of object, required)
  - example: `[]`
  - `code` (`DeleteFindingType.response.409.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteFindingType.response.409.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteFindingType.response.409.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteFindingType.response.409.messages.source`; object, optional)
    - `pointer` (`DeleteFindingType.response.409.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`DeleteFindingType.response.409.success`; boolean, required) — Indicates the request failed.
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

- `Retry-After` (`DeleteFindingType.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`DeleteFindingType.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`DeleteFindingType.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteFindingType.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteFindingType.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteFindingType.response.429.errors.source`; object, optional)
    - `pointer` (`DeleteFindingType.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`DeleteFindingType.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`DeleteFindingType.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteFindingType.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteFindingType.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteFindingType.response.429.messages.source`; object, optional)
    - `pointer` (`DeleteFindingType.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`DeleteFindingType.response.429.success`; boolean, required) — Whether the API call was successful.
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

- `errors` (`DeleteFindingType.response.500.errors`; array of object, required)
  - example: `[]`
  - `code` (`DeleteFindingType.response.500.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteFindingType.response.500.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteFindingType.response.500.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteFindingType.response.500.errors.source`; object, optional)
    - `pointer` (`DeleteFindingType.response.500.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`DeleteFindingType.response.500.messages`; array of object, required)
  - example: `[]`
  - `code` (`DeleteFindingType.response.500.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteFindingType.response.500.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteFindingType.response.500.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteFindingType.response.500.messages.source`; object, optional)
    - `pointer` (`DeleteFindingType.response.500.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`DeleteFindingType.response.500.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/finding-types/methods/delete/index.md
