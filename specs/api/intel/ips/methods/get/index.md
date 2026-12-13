---
title: "Get IP Overview"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get IP Overview

Path: API Reference › Intel › IPs

`GET /accounts/{account_id}/intel/ip`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/ip`

Gets the geolocation, ASN, infrastructure type of the ASN, and any security threat categories of an IP address. **Must provide ip query parameters.** For example, `/intel/ip?ipv4=1.1.1.1` or `/intel/ip?ipv6=2001:db8::1`.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ip-intelligence-get-ip-overview.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `ipv4` (`ip-intelligence-get-ip-overview.query.ipv4`; string, optional)
- `ipv6` (`ip-intelligence-get-ip-overview.query.ipv6`; string, optional)

## Code samples

### cf CLI

```cf
cf intel ips get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/ip \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const ips = await client.intel.ips.get({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(ips);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
ips = client.intel.ips.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(ips)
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
  ips, err := client.Intel.IPs.Get(context.TODO(), intel.IPGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ips)
}

```

## Responses

### 200

Get IP Overview response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "belongs_to_ref": {
        "country": "US",
        "description": "CLOUDFLARENET",
        "id": "autonomous-system--2fa28d71-3549-5a38-af05-770b79ad6ea8",
        "type": "hosting_provider",
        "value": "string"
      },
      "ip": "192.0.2.0",
      "risk_types": [
        {
          "id": 131,
          "name": "Phishing",
          "super_category_id": 21
        }
      ]
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`ip-intelligence-get-ip-overview.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-intelligence-get-ip-overview.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-intelligence-get-ip-overview.response.200.errors.message`; string, required)
- `messages` (`ip-intelligence-get-ip-overview.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-intelligence-get-ip-overview.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-intelligence-get-ip-overview.response.200.messages.message`; string, required)
- `result` (`ip-intelligence-get-ip-overview.response.200.result`; array of object, required)
  - `belongs_to_ref` (`ip-intelligence-get-ip-overview.response.200.result.belongs_to_ref`; object, optional) — Specifies a reference to the autonomous systems (AS) that the IP address belongs to.
    - `country` (`ip-intelligence-get-ip-overview.response.200.result.belongs_to_ref.country`; string, optional)
      - example: `"US"`
    - `description` (`ip-intelligence-get-ip-overview.response.200.result.belongs_to_ref.description`; string, optional)
      - example: `"CLOUDFLARENET"`
    - `id` (`ip-intelligence-get-ip-overview.response.200.result.belongs_to_ref.id`; string, optional)
      - example: `"autonomous-system--2fa28d71-3549-5a38-af05-770b79ad6ea8"`
    - `type` (`ip-intelligence-get-ip-overview.response.200.result.belongs_to_ref.type`; string, optional) — Infrastructure type of this ASN.
      - one of `"hosting_provider"`, `"isp"`, `"organization"` · example: `"hosting_provider"`
    - `value` (`ip-intelligence-get-ip-overview.response.200.result.belongs_to_ref.value`; string, optional)
  - `ip` (`ip-intelligence-get-ip-overview.response.200.result.ip`; intel\_ip, optional)
    - any of the following: `intel_ipv4`, `intel_ipv6`
  - `risk_types` (`ip-intelligence-get-ip-overview.response.200.result.risk_types`; array of object, optional)
    - example: `[{"id":131,"name":"Phishing","super_category_id":21}]`
    - `id` (`ip-intelligence-get-ip-overview.response.200.result.risk_types.id`; number, optional)
    - `name` (`ip-intelligence-get-ip-overview.response.200.result.risk_types.name`; string, optional)
    - `super_category_id` (`ip-intelligence-get-ip-overview.response.200.result.risk_types.super_category_id`; number, optional)
- `success` (`ip-intelligence-get-ip-overview.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`ip-intelligence-get-ip-overview.response.200.result_info`; object, optional)
  - `count` (`ip-intelligence-get-ip-overview.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`ip-intelligence-get-ip-overview.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ip-intelligence-get-ip-overview.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`ip-intelligence-get-ip-overview.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

Get IP Overview response failure.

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`ip-intelligence-get-ip-overview.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-intelligence-get-ip-overview.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ip-intelligence-get-ip-overview.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ip-intelligence-get-ip-overview.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result_info` (`ip-intelligence-get-ip-overview.response.4XX.result_info`; object, optional)
  - `count` (`ip-intelligence-get-ip-overview.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`ip-intelligence-get-ip-overview.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ip-intelligence-get-ip-overview.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`ip-intelligence-get-ip-overview.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`


Source: https://docs.cf-api-docs.workers.dev/api/intel/ips/methods/get/index.md
