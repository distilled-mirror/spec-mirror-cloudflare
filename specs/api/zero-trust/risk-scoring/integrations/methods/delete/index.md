---
title: "Delete a risk score integration."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a risk score integration.

Path: API Reference › Zero Trust › Risk Scoring › Integrations

`DELETE /accounts/{account_id}/zt_risk_scoring/integrations/{integration_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zt_risk_scoring/integrations/{integration_id}`

Removes a Zero Trust risk score integration, disconnecting the external risk signal source.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-zt-risk-score-integration-delete.path.account_id`; string, required)
- `integration_id` (`dlp-zt-risk-score-integration-delete.path.integration_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust risk-scoring integrations delete <integration-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zt_risk_scoring/integrations/$INTEGRATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const integration = await client.zeroTrust.riskScoring.integrations.delete(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(integration);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
integration = client.zero_trust.risk_scoring.integrations.delete(
    integration_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(integration)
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
  integration, err := client.ZeroTrust.RiskScoring.Integrations.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.RiskScoringIntegrationDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", integration)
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

Delete response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`dlp-zt-risk-score-integration-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-zt-risk-score-integration-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-zt-risk-score-integration-delete.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-zt-risk-score-integration-delete.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-zt-risk-score-integration-delete.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-zt-risk-score-integration-delete.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-zt-risk-score-integration-delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-zt-risk-score-integration-delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-zt-risk-score-integration-delete.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-zt-risk-score-integration-delete.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-zt-risk-score-integration-delete.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-zt-risk-score-integration-delete.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-zt-risk-score-integration-delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-zt-risk-score-integration-delete.response.200.result`; object, optional, nullable)

### 4XX

Delete failure response.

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

- `errors` (`dlp-zt-risk-score-integration-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-zt-risk-score-integration-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-zt-risk-score-integration-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-zt-risk-score-integration-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/risk-scoring/integrations/methods/delete/index.md
