---
title: "Scan DNS Records"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Scan DNS Records

> **Deprecated.**

Path: API Reference › DNS › Records

`POST /zones/{zone_id}/dns_records/scan`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records/scan`

Scan for common DNS records on your domain and automatically add them to your zone. Useful if you haven't updated your nameservers yet.

Accepted token permissions (at least one required): `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`dns-records-for-a-zone-scan-dns-records.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf dns records scan
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records/scan \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.dns.records.scan({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(response.recs_added);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.dns.records.scan(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.recs_added)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/dns"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.DNS.Records.Scan(context.TODO(), dns.RecordScanParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.RecsAdded)
}

```

## Responses

### 200

Scan DNS Records response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "recs_added": 5,
    "total_records_parsed": 5
  }
}
```

- `errors` (`dns-records-for-a-zone-scan-dns-records.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-records-for-a-zone-scan-dns-records.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-records-for-a-zone-scan-dns-records.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-records-for-a-zone-scan-dns-records.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-records-for-a-zone-scan-dns-records.response.200.errors.source`; object, optional)
    - `pointer` (`dns-records-for-a-zone-scan-dns-records.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-records-for-a-zone-scan-dns-records.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-records-for-a-zone-scan-dns-records.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-records-for-a-zone-scan-dns-records.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-records-for-a-zone-scan-dns-records.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-records-for-a-zone-scan-dns-records.response.200.messages.source`; object, optional)
    - `pointer` (`dns-records-for-a-zone-scan-dns-records.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-records-for-a-zone-scan-dns-records.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dns-records-for-a-zone-scan-dns-records.response.200.result`; object, optional)
  - `recs_added` (`dns-records-for-a-zone-scan-dns-records.response.200.result.recs_added`; number, optional) — Number of DNS records added.
    - example: `5`
  - `total_records_parsed` (`dns-records-for-a-zone-scan-dns-records.response.200.result.total_records_parsed`; number, optional) — Total number of DNS records parsed.
    - example: `5`

### 4XX

Scan DNS Records response failure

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

- `errors` (`dns-records-for-a-zone-scan-dns-records.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-records-for-a-zone-scan-dns-records.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dns-records-for-a-zone-scan-dns-records.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dns-records-for-a-zone-scan-dns-records.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns/records/methods/scan/index.md
