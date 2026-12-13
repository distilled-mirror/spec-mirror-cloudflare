---
title: "Enable Content Scanning for a zone."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Enable Content Scanning for a zone.

Path: API Reference › Content Scan

`POST /zones/{zone_id}/content-upload-scan/enable`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/content-upload-scan/enable`

Enable Content Scanning for a zone, so that Cloudflare inspects content objects uploaded to the zone and checks them for malware. Scan results populate the `cf.waf.content_scan.*` fields, which you can reference in custom rules and rate limiting rules.

Accepted token permissions (at least one required): `Zone WAF Write`, `Account WAF Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`waf-content-scanning-enable.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/content-upload-scan/enable \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.contentScanning.enable({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.content_scanning.enable(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/content_scanning"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.ContentScanning.Enable(context.TODO(), content_scanning.ContentScanningEnableParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Enable Content Scanning response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`waf-content-scanning-enable.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waf-content-scanning-enable.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-content-scanning-enable.response.200.errors.message`; string, required)
- `messages` (`waf-content-scanning-enable.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waf-content-scanning-enable.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-content-scanning-enable.response.200.messages.message`; string, required)
- `result` (`waf-content-scanning-enable.response.200.result`; any of, required)
  - any of the following: `object`, `array<object>`, `string`
- `success` (`waf-content-scanning-enable.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Enable Content Scanning failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "Authentication error"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`waf-content-scanning-enable.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":10000,"message":"Authentication error"}]`
- `messages` (`waf-content-scanning-enable.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waf-content-scanning-enable.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waf-content-scanning-enable.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/content-scan/methods/enable/index.md
