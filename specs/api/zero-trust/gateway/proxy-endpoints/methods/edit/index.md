---
title: "Update a proxy endpoint"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a proxy endpoint

Path: API Reference › Zero Trust › Gateway › Proxy Endpoints

`PATCH /accounts/{account_id}/gateway/proxy_endpoints/{proxy_endpoint_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/proxy_endpoints/{proxy_endpoint_id}`

Update a configured Zero Trust Gateway proxy endpoint.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `proxy_endpoint_id` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.path.proxy_endpoint_id`; string, required)
  - example: `"ed35569b41ce4d1facfe683550f54086"`
- `account_id` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `ips` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.ips`; array of string, optional) — Specify the list of CIDRs to restrict ingress connections.
- `name` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.name`; string, optional) — Specify the name of the proxy endpoint.
  - example: `"Devops team"`

## Example request

```json
{
  "ips": [
    "192.0.2.1/32"
  ],
  "name": "Devops team"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust gateway proxy-endpoints edit <proxy-endpoint-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/proxy_endpoints/$PROXY_ENDPOINT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Devops team"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const proxyEndpoint = await client.zeroTrust.gateway.proxyEndpoints.edit(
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
proxy_endpoint = client.zero_trust.gateway.proxy_endpoints.edit(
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
  proxyEndpoint, err := client.ZeroTrust.Gateway.ProxyEndpoints.Edit(
    context.TODO(),
    "ed35569b41ce4d1facfe683550f54086",
    zero_trust.GatewayProxyEndpointEditParams{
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

Returns an updated proxy endpoint response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2014-01-01T05:20:00.12345Z",
    "id": "ed35569b41ce4d1facfe683550f54086",
    "ips": [
      "192.0.2.1/32"
    ],
    "kind": "ip",
    "name": "Devops team",
    "subdomain": "oli3n9zkz5.proxy.cloudflare-gateway.com",
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.response.200.result`; zero-trust-gateway\_proxy-endpoints, optional)
  - every option has:
    - `name` (`<option>.name`; string, required) — Specify the name of the proxy endpoint.
      - example: `"Devops team"`
    - `created_at` (`<option>.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `id` (`<option>.id`; string, optional)
      - example: `"ed35569b41ce4d1facfe683550f54086"`
    - `subdomain` (`<option>.subdomain`; string, optional) — Specify the subdomain to use as the destination in the proxy client.
      - example: `"oli3n9zkz5.proxy.cloudflare-gateway.com"`
    - `updated_at` (`<option>.updated_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - one of the following, each adding:
    - `zero-trust-gateway_proxy-endpoint-identity` (`identity`)
      - `kind` (`zero-trust-gateway_proxy-endpoint-identity.kind`; string, required) — The proxy endpoint kind
        - one of `"identity"` · example: `"identity"`
    - `zero-trust-gateway_proxy-endpoint-ip` (`ip`)
      - `ips` (`zero-trust-gateway_proxy-endpoint-ip.ips`; array of string, required) — Specify the list of CIDRs to restrict ingress connections.
      - `kind` (`zero-trust-gateway_proxy-endpoint-ip.kind`; string, optional) — The proxy endpoint kind
        - one of `"ip"` · example: `"ip"`
  - discriminator: `kind`

### 4XX

Returns an updated proxy endpoint response failure.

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

- `errors` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-proxy-endpoints-update-proxy-endpoint.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/proxy-endpoints/methods/edit/index.md
