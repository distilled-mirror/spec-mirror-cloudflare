---
title: "Clear the risk score for a particular user"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Clear the risk score for a particular user

Path: API Reference › Zero Trust › Risk Scoring

`POST /accounts/{account_id}/zt_risk_scoring/{user_id}/reset`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zt_risk_scoring/{user_id}/reset`

Resets the risk score of one user. Risk events before the reset do not count toward the score
of the user.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`dlp-risk-score-reset-post.path.account_id`; string, required) — Cloudflare account tag.
  - example: `"0ee7ea44703746e777422a5a11d797b9"`
- `user_id` (`dlp-risk-score-reset-post.path.user_id`; string, required) — User ID (UUID v4).
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf zero-trust risk-scoring reset <user-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zt_risk_scoring/$USER_ID/reset \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.riskScoring.reset('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: 'account_id',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.risk_scoring.reset(
    user_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(response)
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
  response, err := client.ZeroTrust.RiskScoring.Reset(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.RiskScoringResetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

The risk score of the user is reset. The result is null.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`dlp-risk-score-reset-post.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-risk-score-reset-post.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-risk-score-reset-post.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-risk-score-reset-post.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-risk-score-reset-post.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-risk-score-reset-post.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-risk-score-reset-post.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-risk-score-reset-post.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-risk-score-reset-post.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-risk-score-reset-post.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-risk-score-reset-post.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-risk-score-reset-post.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-risk-score-reset-post.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-risk-score-reset-post.response.200.result`; object, optional, nullable) — Empty result.

### 4XX

Failed to reset the risk score of the user.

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

- `errors` (`dlp-risk-score-reset-post.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-risk-score-reset-post.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-risk-score-reset-post.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-risk-score-reset-post.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/risk-scoring/methods/reset/index.md
