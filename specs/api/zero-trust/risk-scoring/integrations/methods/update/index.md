---
title: "Update a risk score integration."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a risk score integration.

Path: API Reference › Zero Trust › Risk Scoring › Integrations

`PUT /accounts/{account_id}/zt_risk_scoring/integrations/{integration_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zt_risk_scoring/integrations/{integration_id}`

Overwrite the reference_id, tenant_url, and active values with the ones provided.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-zt-risk-score-integration-update.path.account_id`; string, required)
- `integration_id` (`dlp-zt-risk-score-integration-update.path.integration_id`; string, required)
  - format: `uuid`

## Request body

_Required._

- `active` (`dlp-zt-risk-score-integration-update.active`; boolean, required) — Whether this integration is enabled. If disabled, no risk changes will be exported to the third-party.
- `tenant_url` (`dlp-zt-risk-score-integration-update.tenant_url`; string, required) — The base url of the tenant, e.g. "https://tenant.okta.com".
  - format: `uri`
- `reference_id` (`dlp-zt-risk-score-integration-update.reference_id`; string, optional, nullable) — A reference id that can be supplied by the client. Currently this should be set to the Access-Okta IDP ID (a UUIDv4). https://developers.cloudflare.com/api/operations/access-identity-providers-get-an-access-identity-provider

## Example request

```json
{
  "active": true,
  "reference_id": "string",
  "tenant_url": "http://example.com"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust risk-scoring integrations update <integration-id> \
    --active \
    --tenant-url <tenant-url>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zt_risk_scoring/integrations/$INTEGRATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"active":true,"tenant_url":"<tenant_url>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const integration = await client.zeroTrust.riskScoring.integrations.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: 'account_id',
    active: true,
    tenant_url: 'https://example.com',
  },
);

console.log(integration.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
integration = client.zero_trust.risk_scoring.integrations.update(
    integration_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    active=True,
    tenant_url="https://example.com",
)
print(integration.id)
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
  integration, err := client.ZeroTrust.RiskScoring.Integrations.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.RiskScoringIntegrationUpdateParams{
      AccountID: cloudflare.F("account_id"),
      Active: cloudflare.F(true),
      TenantURL: cloudflare.F("https://example.com"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", integration.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_risk_scoring_integration" "example_zero_trust_risk_scoring_integration" {
  account_id = "account_id"
  integration_type = "Okta"
  tenant_url = "https://example.com"
  reference_id = "reference_id"
}

# Import an existing cloudflare_zero_trust_risk_scoring_integration:
# terraform import cloudflare_zero_trust_risk_scoring_integration.example '<account_id>/<integration_id>'
```

## Responses

### 200

Update response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account_tag": "string",
    "active": true,
    "created_at": "2019-08-24T14:15:22Z",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "integration_type": "Okta",
    "reference_id": "string",
    "tenant_url": "string",
    "well_known_url": "string"
  }
}
```

- `errors` (`dlp-zt-risk-score-integration-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-zt-risk-score-integration-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-zt-risk-score-integration-update.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-zt-risk-score-integration-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-zt-risk-score-integration-update.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-zt-risk-score-integration-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-zt-risk-score-integration-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-zt-risk-score-integration-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-zt-risk-score-integration-update.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-zt-risk-score-integration-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-zt-risk-score-integration-update.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-zt-risk-score-integration-update.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-zt-risk-score-integration-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-zt-risk-score-integration-update.response.200.result`; object, optional)
  - `account_tag` (`dlp-zt-risk-score-integration-update.response.200.result.account_tag`; string, required) — The Cloudflare account tag.
  - `active` (`dlp-zt-risk-score-integration-update.response.200.result.active`; boolean, required) — Whether this integration is enabled and should export changes in risk score.
  - `created_at` (`dlp-zt-risk-score-integration-update.response.200.result.created_at`; string, required) — When the integration was created in RFC3339 format.
    - format: `date-time`
  - `id` (`dlp-zt-risk-score-integration-update.response.200.result.id`; string, required) — The id of the integration, a UUIDv4.
    - format: `uuid`
  - `integration_type` (`dlp-zt-risk-score-integration-update.response.200.result.integration_type`; string, required)
    - one of `"Okta"`
  - `reference_id` (`dlp-zt-risk-score-integration-update.response.200.result.reference_id`; string, required) — A reference ID defined by the client. Should be set to the Access-Okta IDP integration ID. Useful when the risk-score integration needs to be associated with a secondary asset and recalled using that ID.
  - `tenant_url` (`dlp-zt-risk-score-integration-update.response.200.result.tenant_url`; string, required) — The base URL for the tenant. E.g. "https://tenant.okta.com".
  - `well_known_url` (`dlp-zt-risk-score-integration-update.response.200.result.well_known_url`; string, required) — The URL for the Shared Signals Framework configuration, e.g. "/.well-known/sse-configuration/{integration_uuid}/". https://openid.net/specs/openid-sse-framework-1_0.html#rfc.section.6.2.1.

### 4XX

Update failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`dlp-zt-risk-score-integration-update.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-zt-risk-score-integration-update.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-zt-risk-score-integration-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-zt-risk-score-integration-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/risk-scoring/integrations/methods/update/index.md
