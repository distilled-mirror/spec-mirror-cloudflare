---
title: "Cloudflare/JD Cloud IP Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Cloudflare/JD Cloud IP Details

Path: API Reference › IPs

`GET /ips`

URL: `https://api.cloudflare.com/client/v4/ips`

Get IPs used on the Cloudflare/JD Cloud network, see https://www.cloudflare.com/ips for Cloudflare IPs or https://developers.cloudflare.com/china-network/reference/infrastructure/ for JD Cloud IPs.

## Authentication

## Query parameters

- `networks` (`cloudflare-ips-cloudflare-ip-details.query.networks`; string, optional) — Specified as `jdcloud` to list IPs used by JD Cloud data centers.

## Code samples

### cf CLI

```cf
cf ips list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/ips \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare();

const ips = await client.ips.list();

console.log(ips);
```

### Python

```python
from cloudflare import Cloudflare

client = Cloudflare()
ips = client.ips.list()
print(ips)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ips"
)

func main() {
  client := cloudflare.NewClient(

  )
  ips, err := client.IPs.List(context.TODO(), ips.IPListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ips)
}

```

### Terraform

```terraform
data "cloudflare_ip_ranges" "example_ip_ranges" {
  networks = "networks"
}
```

## Responses

### 200

Cloudflare IP Details response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "etag": "a8e453d9d129a3769407127936edfdb0",
    "ipv4_cidrs": [
      "199.27.128.0/21"
    ],
    "ipv6_cidrs": [
      "2400:cb00::/32"
    ]
  }
}
```

- `errors` (`cloudflare-ips-cloudflare-ip-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-ips-cloudflare-ip-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-ips-cloudflare-ip-details.response.200.errors.message`; string, required)
  - `documentation_url` (`cloudflare-ips-cloudflare-ip-details.response.200.errors.documentation_url`; string, optional)
  - `source` (`cloudflare-ips-cloudflare-ip-details.response.200.errors.source`; object, optional)
    - `pointer` (`cloudflare-ips-cloudflare-ip-details.response.200.errors.source.pointer`; string, optional)
- `messages` (`cloudflare-ips-cloudflare-ip-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-ips-cloudflare-ip-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-ips-cloudflare-ip-details.response.200.messages.message`; string, required)
  - `documentation_url` (`cloudflare-ips-cloudflare-ip-details.response.200.messages.documentation_url`; string, optional)
  - `source` (`cloudflare-ips-cloudflare-ip-details.response.200.messages.source`; object, optional)
    - `pointer` (`cloudflare-ips-cloudflare-ip-details.response.200.messages.source.pointer`; string, optional)
- `success` (`cloudflare-ips-cloudflare-ip-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`cloudflare-ips-cloudflare-ip-details.response.200.result`; one of, optional)
  - every option has:
    - `etag` (`<option>.etag`; string, optional) — A digest of the IP data. Useful for determining if the data has changed.
      - example: `"a8e453d9d129a3769407127936edfdb0"`
    - `ipv4_cidrs` (`<option>.ipv4_cidrs`; array of string, optional) — List of Cloudflare IPv4 CIDR addresses.
    - `ipv6_cidrs` (`<option>.ipv6_cidrs`; array of string, optional) — List of Cloudflare IPv6 CIDR addresses.
  - one of the following, each adding:
    - `public-ip_ips`
    - `public-ip_ips_jdcloud`
      - `jdcloud_cidrs` (`public-ip_ips_jdcloud.jdcloud_cidrs`; array of string, optional) — List IPv4 and IPv6 CIDRs, only populated if `?networks=jdcloud` is used.

### 4XX

Cloudflare IP Details response failure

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
  "success": false,
  "result": null
}
```

- `errors` (`cloudflare-ips-cloudflare-ip-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-ips-cloudflare-ip-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`cloudflare-ips-cloudflare-ip-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`cloudflare-ips-cloudflare-ip-details.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/ips/methods/list/index.md
