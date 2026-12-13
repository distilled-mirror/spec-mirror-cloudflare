---
title: "List proxy endpoints"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List proxy endpoints

Path: API Reference › Zero Trust › Gateway › Proxy Endpoints

`GET /accounts/{account_id}/gateway/proxy_endpoints`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/proxy_endpoints`

List all Zero Trust Gateway proxy endpoints for an account.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `filter` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.query.filter`; array\<any of\>, optional) — Filter the returned proxy endpoints by one or more `field:value` pairs. Repeat the parameter to apply multiple filters; they are combined with logical AND (an endpoint must satisfy every filter to be returned). Supported fields and their matching behaviour: * `name` — case-insensitive substring match on the endpoint name. * `id` — substring match on the endpoint ID (UUID), with or without dashes. * `kind` — exact match on the endpoint kind. The value must be `ip` or `identity`; any other value returns `400`. Each entry must match one of the per-field patterns below: the field must be one of `name`, `id`, or `kind`; `name`/`id` accept any value, while `kind` only accepts `ip` or `identity`.
  - example: `["kind:identity"]`
  - any of the following: `string`, `string`, `string`
- `search` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.query.search`; string, optional) — Case-insensitive substring match on the endpoint name. When combined with `filter`, both must match (logical AND).
- `order_by` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.query.order_by`; string, optional) — Field to sort the returned endpoints by. When omitted, the order of results is unspecified. Supported values: * `name` — sort alphabetically by endpoint name. * `created_at` — sort by creation time; defaults to descending unless `direction` is set. * `updated_at` — sort by last-modified time; defaults to descending unless `direction` is set.
  - one of `"name"`, `"created_at"`, `"updated_at"`
- `direction` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.query.direction`; string, optional) — Sort direction. Only takes effect when `order_by` is also provided; it is ignored otherwise. When `direction` is omitted the effective direction is field-specific: `created_at` and `updated_at` default to descending (newest first); `name` defaults to ascending. * `asc` — ascending. * `desc` — descending.
  - one of `"asc"`, `"desc"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway proxy-endpoints list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/proxy_endpoints \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const proxyEndpoint of client.zeroTrust.gateway.proxyEndpoints.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(proxyEndpoint);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.gateway.proxy_endpoints.list(
    account_id="699d98642c564d2e855e9661899b7252",
)
page = page.result[0]
print(page)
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
  page, err := client.ZeroTrust.Gateway.ProxyEndpoints.List(context.TODO(), zero_trust.GatewayProxyEndpointListParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_gateway_proxy_endpoint" "example_zero_trust_gateway_proxy_endpoint" {
  account_id = "699d98642c564d2e855e9661899b7252"
  proxy_endpoint_id = "ed35569b41ce4d1facfe683550f54086"
}

data "cloudflare_zero_trust_gateway_proxy_endpoints" "example_zero_trust_gateway_proxy_endpoints" {
  account_id = "699d98642c564d2e855e9661899b7252"
  direction = "asc"
  filter = ["string"]
  order_by = "name"
  search = "search"
}
```

## Responses

### 200

Returns a list of proxy endpoints response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  },
  "result": [
    {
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
  ]
}
```

- `errors` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.200.result_info`; object, optional)
  - `count` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.200.result_info.count`; number, optional) — Indicate the total number of results for the requested service.
    - example: `1`
  - `page` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.200.result_info.page`; number, optional) — Indicate the current page within a paginated list of results.
    - example: `1`
  - `per_page` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.200.result_info.per_page`; number, optional) — Indicate the number of results per page.
    - example: `20`
  - `total_count` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.200.result_info.total_count`; number, optional) — Indicate the total results available without any search parameters.
    - example: `2000`
- `result` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.200.result`; array of zero-trust-gateway\_proxy-endpoints, optional)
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

Returns a list of proxy endpoints response failure.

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

- `errors` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-proxy-endpoints-list-proxy-endpoints.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/proxy-endpoints/methods/list/index.md
