---
title: "Trigger DNS Record Scan"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Trigger DNS Record Scan

Path: API Reference › DNS › Records

`POST /zones/{zone_id}/dns_records/scan/trigger`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records/scan/trigger`

Initiates an asynchronous scan for common DNS records on your domain. Note that this **does not** automatically add records to your zone. The scan runs in the background, and results can be reviewed later using the `/scan/review` endpoints. Useful if you haven't updated your nameservers yet.

Accepted token permissions (at least one required): `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`dns-records-for-a-zone-trigger-dns-scan.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf dns records scan-trigger
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records/scan/trigger \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.dns.records.scanTrigger({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.dns.records.scan_trigger(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.errors)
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
  response, err := client.DNS.Records.ScanTrigger(context.TODO(), dns.RecordScanTriggerParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Errors)
}

```

## Responses

### 200

Trigger DNS Records Scan Response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`dns-records-for-a-zone-trigger-dns-scan.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-records-for-a-zone-trigger-dns-scan.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-records-for-a-zone-trigger-dns-scan.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-records-for-a-zone-trigger-dns-scan.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-records-for-a-zone-trigger-dns-scan.response.200.errors.source`; object, optional)
    - `pointer` (`dns-records-for-a-zone-trigger-dns-scan.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-records-for-a-zone-trigger-dns-scan.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-records-for-a-zone-trigger-dns-scan.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-records-for-a-zone-trigger-dns-scan.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-records-for-a-zone-trigger-dns-scan.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-records-for-a-zone-trigger-dns-scan.response.200.messages.source`; object, optional)
    - `pointer` (`dns-records-for-a-zone-trigger-dns-scan.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-records-for-a-zone-trigger-dns-scan.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Trigger DNS Records Scan response failure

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

- `errors` (`dns-records-for-a-zone-trigger-dns-scan.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-records-for-a-zone-trigger-dns-scan.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dns-records-for-a-zone-trigger-dns-scan.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dns-records-for-a-zone-trigger-dns-scan.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns/records/methods/scan-trigger/index.md
