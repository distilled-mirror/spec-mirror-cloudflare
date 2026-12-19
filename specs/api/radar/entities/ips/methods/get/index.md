---
title: "Get IP address details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get IP address details

Path: API Reference › Radar › Entities › IPs

`GET /radar/entities/ip`

URL: `https://api.cloudflare.com/client/v4/radar/entities/ip`

Retrieves IP address information.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `ip` (`radar-get-entities-ip.query.ip`; any of, required) — IP address.
  - example: `"8.8.8.8"`
  - any of the following: `string`, `string`
- `format` (`radar-get-entities-ip.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar entities ips get \
    --ip <ip>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/entities/ip \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "ip=$IP"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const entity = await client.radar.entities.get({ ip: '8.8.8.8' });

console.log(entity.ip);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
entity = client.radar.entities.get(
    ip="8.8.8.8",
)
print(entity.ip)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/radar"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  entity, err := client.Radar.Entities.Get(context.TODO(), radar.EntityGetParams{
    IP: cloudflare.F("8.8.8.8"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", entity.IP)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "ip": {
      "asn": "15169",
      "asnLocation": "US",
      "asnName": "GOOGLE",
      "asnOrgName": "Google LLC",
      "ip": "8.8.8.8",
      "ipVersion": "IPv4",
      "location": "GB",
      "locationName": "United Kingdom"
    }
  },
  "success": true
}
```

- `result` (`radar-get-entities-ip.response.200.result`; object, required)
  - `ip` (`radar-get-entities-ip.response.200.result.ip`; object, required)
    - `asn` (`radar-get-entities-ip.response.200.result.ip.asn`; string, required)
      - example: `"15169"`
    - `asnLocation` (`radar-get-entities-ip.response.200.result.ip.asnLocation`; string, required)
      - example: `"US"`
    - `asnName` (`radar-get-entities-ip.response.200.result.ip.asnName`; string, required)
      - example: `"GOOGLE"`
    - `asnOrgName` (`radar-get-entities-ip.response.200.result.ip.asnOrgName`; string, required)
      - example: `"Google LLC"`
    - `ip` (`radar-get-entities-ip.response.200.result.ip.ip`; string, required)
      - example: `"8.8.8.8"`
    - `ipVersion` (`radar-get-entities-ip.response.200.result.ip.ipVersion`; string, required)
      - example: `"IPv4"`
    - `location` (`radar-get-entities-ip.response.200.result.ip.location`; string, required)
      - example: `"GB"`
    - `locationName` (`radar-get-entities-ip.response.200.result.ip.locationName`; string, required)
      - example: `"United Kingdom"`
- `success` (`radar-get-entities-ip.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-entities-ip.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/entities/ips/methods/get/index.md
