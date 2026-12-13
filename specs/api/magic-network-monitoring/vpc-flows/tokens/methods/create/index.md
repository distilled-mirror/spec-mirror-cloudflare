---
title: "Generate authentication token for VPC flow logs export."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Generate authentication token for VPC flow logs export.

Path: API Reference › Magic Network Monitoring › VPC Flows › Tokens

`POST /accounts/{account_id}/mnm/vpc-flows/token`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/mnm/vpc-flows/token`

Generate authentication token for VPC flow logs export.

Accepted token permissions (at least one required): `Magic Network Monitoring Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`magic-network-monitoring-vpc-flows-generate-authentication-token.path.account_id`; string, required)
  - example: `"6f91088a406011ed95aed352566e8d4c"`

## Code samples

### cf CLI

```cf
cf magic-network-monitoring vpc-flows tokens create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/mnm/vpc-flows/token \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const token = await client.magicNetworkMonitoring.vpcFlows.tokens.create({
  account_id: '6f91088a406011ed95aed352566e8d4c',
});

console.log(token);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
token = client.magic_network_monitoring.vpc_flows.tokens.create(
    account_id="6f91088a406011ed95aed352566e8d4c",
)
print(token)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/magic_network_monitoring"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  token, err := client.MagicNetworkMonitoring.VPCFlows.Tokens.New(context.TODO(), magic_network_monitoring.VPCFlowTokenNewParams{
    AccountID: cloudflare.F("6f91088a406011ed95aed352566e8d4c"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", token)
}

```

## Responses

### 200

Generate authentication token for VPC flow logs export response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": "JWE/JWT auth token",
  "success": true
}
```

- `errors` (`magic-network-monitoring-vpc-flows-generate-authentication-token.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-network-monitoring-vpc-flows-generate-authentication-token.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-network-monitoring-vpc-flows-generate-authentication-token.response.200.errors.message`; string, required)
- `messages` (`magic-network-monitoring-vpc-flows-generate-authentication-token.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-network-monitoring-vpc-flows-generate-authentication-token.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-network-monitoring-vpc-flows-generate-authentication-token.response.200.messages.message`; string, required)
- `result` (`magic-network-monitoring-vpc-flows-generate-authentication-token.response.200.result`; string, required) — Authentication token to be used for VPC Flows export authentication.
  - example: `"JWE/JWT auth token"`
- `success` (`magic-network-monitoring-vpc-flows-generate-authentication-token.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Generate authentication token for VPC flow logs export failure.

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

- `errors` (`magic-network-monitoring-vpc-flows-generate-authentication-token.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-network-monitoring-vpc-flows-generate-authentication-token.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-network-monitoring-vpc-flows-generate-authentication-token.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-network-monitoring-vpc-flows-generate-authentication-token.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-network-monitoring/vpc-flows/tokens/methods/create/index.md
