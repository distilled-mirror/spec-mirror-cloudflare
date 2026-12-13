---
title: "Get ASN Subnets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get ASN Subnets

Path: API Reference › Intel › ASN › Subnets

`GET /accounts/{account_id}/intel/asn/{asn}/subnets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/asn/{asn}/subnets`

Get ASN Subnets.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `asn` (`asn-intelligence-get-asn-subnets.path.asn`; integer, required)
- `account_id` (`asn-intelligence-get-asn-subnets.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf intel asn subnets list \
    --asn <asn>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/asn/$ASN/subnets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const subnet = await client.intel.asn.subnets.get(0, {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(subnet.asn);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
subnet = client.intel.asn.subnets.get(
    asn=0,
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(subnet.asn)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/intel"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  subnet, err := client.Intel.ASN.Subnets.Get(
    context.TODO(),
    int64(0),
    intel.ASNSubnetGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", subnet.ASN)
}

```

## Responses

### 200

Get ASN Subnets response.

#### Example

```json
{
  "asn": 0,
  "count": 1,
  "ip_count_total": 0,
  "page": 1,
  "per_page": 20,
  "subnets": [
    "192.0.2.0/24",
    "2001:DB8::/32"
  ]
}
```

- `asn` (`asn-intelligence-get-asn-subnets.response.200.asn`; integer, optional)
- `count` (`asn-intelligence-get-asn-subnets.response.200.count`; number, optional) — Total results returned based on your search parameters.
  - example: `1`
- `ip_count_total` (`asn-intelligence-get-asn-subnets.response.200.ip_count_total`; integer, optional)
- `page` (`asn-intelligence-get-asn-subnets.response.200.page`; number, optional) — Current page within paginated list of results.
  - example: `1`
- `per_page` (`asn-intelligence-get-asn-subnets.response.200.per_page`; number, optional) — Number of results per page of results.
  - example: `20`
- `subnets` (`asn-intelligence-get-asn-subnets.response.200.subnets`; array of string, optional)
  - example: `["192.0.2.0/24","2001:DB8::/32"]`

### 4XX

Get ASN Subnets response failure.

#### Example

```json
{
  "asn": 0,
  "count": 1,
  "ip_count_total": 0,
  "page": 1,
  "per_page": 20,
  "subnets": [
    "192.0.2.0/24",
    "2001:DB8::/32"
  ],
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

- `errors` (`asn-intelligence-get-asn-subnets.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`asn-intelligence-get-asn-subnets.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`asn-intelligence-get-asn-subnets.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`asn-intelligence-get-asn-subnets.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `asn` (`asn-intelligence-get-asn-subnets.response.4XX.asn`; integer, optional)
- `count` (`asn-intelligence-get-asn-subnets.response.4XX.count`; number, optional) — Total results returned based on your search parameters.
  - example: `1`
- `ip_count_total` (`asn-intelligence-get-asn-subnets.response.4XX.ip_count_total`; integer, optional)
- `page` (`asn-intelligence-get-asn-subnets.response.4XX.page`; number, optional) — Current page within paginated list of results.
  - example: `1`
- `per_page` (`asn-intelligence-get-asn-subnets.response.4XX.per_page`; number, optional) — Number of results per page of results.
  - example: `20`
- `subnets` (`asn-intelligence-get-asn-subnets.response.4XX.subnets`; array of string, optional)
  - example: `["192.0.2.0/24","2001:DB8::/32"]`


Source: https://docs.cf-api-docs.workers.dev/api/intel/asn/subnets/methods/list/index.md
