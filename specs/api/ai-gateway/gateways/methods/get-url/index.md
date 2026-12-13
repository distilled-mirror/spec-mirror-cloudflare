---
title: "Get Gateway URL"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Gateway URL

Path: API Reference › AI Gateway › Gateways

`GET /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/url/{provider}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/url/{provider}`

Retrieves the endpoint URL for an AI Gateway.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `gateway_id` (`aig-config-get-gateway-url.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
- `account_id` (`aig-config-get-gateway-url.path.account_id`; string, required)
  - example: `"0d37909e38d3e99c29fa2cd343ac421a"`
- `provider` (`aig-config-get-gateway-url.path.provider`; string, required)
  - example: `"workers-ai"`

## Code samples

### cf CLI

```cf
cf ai-gateway gateways get-url <ai-gateway-provider> \
    --gateway-id <gateway-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/url/$PROVIDER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const url = await client.aiGateway.urls.get('workers-ai', {
  account_id: '0d37909e38d3e99c29fa2cd343ac421a',
  gateway_id: 'my-gateway',
});

console.log(url);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
url = client.ai_gateway.urls.get(
    provider="workers-ai",
    account_id="0d37909e38d3e99c29fa2cd343ac421a",
    gateway_id="my-gateway",
)
print(url)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  url, err := client.AIGateway.URLs.Get(
    context.TODO(),
    "my-gateway",
    "workers-ai",
    ai_gateway.URLGetParams{
      AccountID: cloudflare.F("0d37909e38d3e99c29fa2cd343ac421a"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", url)
}

```

## Responses

### 200

Returns the log details

#### Example

```json
{
  "result": "string",
  "success": true
}
```

- `result` (`aig-config-get-gateway-url.response.200.result`; string, required)
- `success` (`aig-config-get-gateway-url.response.200.success`; boolean, required)

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`aig-config-get-gateway-url.response.400.errors`; array of object, required)
  - `message` (`aig-config-get-gateway-url.response.400.errors.message`; string, required)
- `result` (`aig-config-get-gateway-url.response.400.result`; object, required)
- `success` (`aig-config-get-gateway-url.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/gateways/methods/get-url/index.md
