---
title: "Delete a proxy endpoint"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a proxy endpoint

Path: API Reference › Zero Trust › Gateway › Proxy Endpoints

`DELETE /accounts/{account_id}/gateway/proxy_endpoints/{proxy_endpoint_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/proxy_endpoints/{proxy_endpoint_id}`

Delete a configured Zero Trust Gateway proxy endpoint.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `proxy_endpoint_id` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.path.proxy_endpoint_id`; string, required)
  - example: `"ed35569b41ce4d1facfe683550f54086"`
- `account_id` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway proxy-endpoints delete <proxy-endpoint-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/proxy_endpoints/$PROXY_ENDPOINT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const proxyEndpoint = await client.zeroTrust.gateway.proxyEndpoints.delete(
  'ed35569b41ce4d1facfe683550f54086',
  { account_id: '699d98642c564d2e855e9661899b7252' },
);

console.log(proxyEndpoint);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
proxy_endpoint = client.zero_trust.gateway.proxy_endpoints.delete(
    proxy_endpoint_id="ed35569b41ce4d1facfe683550f54086",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(proxy_endpoint)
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
  proxyEndpoint, err := client.ZeroTrust.Gateway.ProxyEndpoints.Delete(
    context.TODO(),
    "ed35569b41ce4d1facfe683550f54086",
    zero_trust.GatewayProxyEndpointDeleteParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", proxyEndpoint)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_gateway_proxy_endpoint" "example_zero_trust_gateway_proxy_endpoint" {
  account_id = "699d98642c564d2e855e9661899b7252"
  name = "Devops team"
  kind = "ip"
}

# Import an existing cloudflare_zero_trust_gateway_proxy_endpoint:
# terraform import cloudflare_zero_trust_gateway_proxy_endpoint.example '<account_id>/<proxy_endpoint_id>'
```

## Responses

### 200

Returns a deleted proxy endpoint response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.response.200.result`; object, optional)

### 4XX

Returns a deleted proxy endpoint response failure.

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

- `errors` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-proxy-endpoints-delete-proxy-endpoint.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/proxy-endpoints/methods/delete/index.md
