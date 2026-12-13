---
title: "Update configuration for risk behaviors"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update configuration for risk behaviors

Path: API Reference › Zero Trust › Risk Scoring › Behaviours

`PUT /accounts/{account_id}/zt_risk_scoring/behaviors`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zt_risk_scoring/behaviors`

Updates the configuration of one or more risk behaviors for an account. The server skips an
unknown behavior, and a behavior that the account does not have the gates or entitlements for.
The response contains all behaviors for the account.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`dlp-risk-score-behaviors-put.path.account_id`; string, required) — Cloudflare account tag.
  - example: `"0ee7ea44703746e777422a5a11d797b9"`

## Request body

_Required._

- `behaviors` (`dlp-risk-score-behaviors-put.behaviors`; map of risk-scoring\_UpdateBehavior, required) — Settings for each behavior to update, keyed by behavior ID.

## Example request

```json
{
  "behaviors": {
    "property1": {
      "enabled": true,
      "points": 50,
      "risk_level": "info"
    },
    "property2": {
      "enabled": true,
      "points": 50,
      "risk_level": "info"
    }
  }
}
```

## Code samples

### cf CLI

```cf
cf zero-trust risk-scoring behaviours update \
    --behaviors <behaviors>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zt_risk_scoring/behaviors \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"behaviors":{}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const behaviour = await client.zeroTrust.riskScoring.behaviours.update({
  account_id: 'account_id',
  behaviors: { foo: { enabled: true, risk_level: 'info' } },
});

console.log(behaviour.behaviors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
behaviour = client.zero_trust.risk_scoring.behaviours.update(
    account_id="account_id",
    behaviors={
        "foo": {
            "enabled": True,
            "risk_level": "info",
        }
    },
)
print(behaviour.behaviors)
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
  behaviour, err := client.ZeroTrust.RiskScoring.Behaviours.Update(context.TODO(), zero_trust.RiskScoringBehaviourUpdateParams{
    AccountID: cloudflare.F("account_id"),
    Behaviors: cloudflare.F(map[string]zero_trust.RiskScoringBehaviourUpdateParamsBehaviors{
    "foo": zero_trust.RiskScoringBehaviourUpdateParamsBehaviors{
      Enabled: cloudflare.F(true),
      RiskLevel: cloudflare.F(zero_trust.RiskScoringBehaviourUpdateParamsBehaviorsRiskLevelInfo),
    },
    }),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", behaviour.Behaviors)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_risk_behavior" "example_zero_trust_risk_behavior" {
  account_id = "account_id"
  behaviors = {
    foo = {
      enabled = true
      risk_level = "info"
    }
  }
}
```

## Responses

### 200

Risk behaviors for the account after the update.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "behaviors": {
      "property1": {
        "description": "A user signed in from two locations that are too far apart for the time between them.",
        "enabled": true,
        "name": "Impossible travel",
        "points": 85,
        "risk_level": "info"
      },
      "property2": {
        "description": "A user signed in from two locations that are too far apart for the time between them.",
        "enabled": true,
        "name": "Impossible travel",
        "points": 85,
        "risk_level": "info"
      }
    }
  }
}
```

- `errors` (`dlp-risk-score-behaviors-put.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-risk-score-behaviors-put.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-risk-score-behaviors-put.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-risk-score-behaviors-put.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-risk-score-behaviors-put.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-risk-score-behaviors-put.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-risk-score-behaviors-put.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-risk-score-behaviors-put.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-risk-score-behaviors-put.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-risk-score-behaviors-put.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-risk-score-behaviors-put.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-risk-score-behaviors-put.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-risk-score-behaviors-put.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-risk-score-behaviors-put.response.200.result`; object, optional) — Risk behaviors, keyed by behavior ID.
  - `behaviors` (`dlp-risk-score-behaviors-put.response.200.result.behaviors`; map of risk-scoring\_Behavior, required) — Risk behaviors, keyed by behavior ID.

### 4XX

Failed to update risk behaviors.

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

- `errors` (`dlp-risk-score-behaviors-put.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-risk-score-behaviors-put.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-risk-score-behaviors-put.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-risk-score-behaviors-put.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/risk-scoring/behaviours/methods/update/index.md
