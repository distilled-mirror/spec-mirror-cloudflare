---
title: "List Zero Trust Gateway DNS destination IPv4 address pairs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Zero Trust Gateway DNS destination IPv4 address pairs

Path: API Reference › Zero Trust › Gateway › DNS Destination IPs

`GET /accounts/{account_id}/gateway/dns_destination_ips`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/dns_destination_ips`

List Zero Trust Gateway IPv4 address pairs for an account.

Accepted token permissions (at least one required): `Cloudflare Zero Trust Secure DNS Locations Write`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-dns-destination-ips-list-dns-destination-ips.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway dns-destination-ips list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/dns_destination_ips \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const dnsDestinationIPListResponse of client.zeroTrust.gateway.dnsDestinationIPs.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(dnsDestinationIPListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.gateway.dns_destination_ips.list(
    account_id="699d98642c564d2e855e9661899b7252",
)
page = page.result[0]
print(page.id)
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
  page, err := client.ZeroTrust.Gateway.DNSDestinationIPs.List(context.TODO(), zero_trust.GatewayDNSDestinationIPListParams{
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
data "cloudflare_zero_trust_gateway_dns_destination_ips_list" "example_zero_trust_gateway_dns_destination_ips_list" {
  account_id = "699d98642c564d2e855e9661899b7252"
}
```

## Responses

### 200

List Zero Trust Gateway DNS destination IPv4 address pairs response.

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
      "backup_ip": "172.64.36.2",
      "id": "0e4a32c6-6fb8-4858-9296-98f51631e8e6",
      "pair_type": "shared",
      "primary_ip": "172.64.36.1"
    }
  ]
}
```

- `errors` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.errors.message`; string, required)
- `messages` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.messages.message`; string, required)
- `success` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.result_info`; object, optional)
  - `count` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.result_info.count`; number, optional) — Indicate the total number of results for the requested service.
    - example: `1`
  - `page` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.result_info.page`; number, optional) — Indicate the current page within a paginated list of results.
    - example: `1`
  - `per_page` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.result_info.per_page`; number, optional) — Indicate the number of results per page.
    - example: `20`
  - `total_count` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.result_info.total_count`; number, optional) — Indicate the total results available without any search parameters.
    - example: `2000`
- `result` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.result`; array of object, optional)
  - `backup_ip` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.result.backup_ip`; string, required)
    - example: `"172.64.36.2"`
  - `id` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.result.id`; string, required)
    - example: `"0e4a32c6-6fb8-4858-9296-98f51631e8e6"`
  - `pair_type` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.result.pair_type`; string, required) — Specify whether the pair shared across multiple accounts (shared) or available exclusively to this account. Non-shared pairs can contain Cloudflare-owned IPs (dedicated) or customer-provided IPs (byoip).
    - one of `"shared"`, `"dedicated"`, `"byoip"` · example: `"shared"`
  - `primary_ip` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.200.result.primary_ip`; string, required)
    - example: `"172.64.36.1"`

### 4XX

List Zero Trust Gateway DNS destination IPv4 address pairs response failure.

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

- `errors` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-dns-destination-ips-list-dns-destination-ips.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/dns-destination-ips/methods/list/index.md
