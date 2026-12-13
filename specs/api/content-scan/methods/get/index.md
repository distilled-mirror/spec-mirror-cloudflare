---
title: "Get the Content Scanning status for a zone."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get the Content Scanning status for a zone.

Path: API Reference › Content Scan

`GET /zones/{zone_id}/content-upload-scan/settings`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/content-upload-scan/settings`

Get the current Content Scanning status for the zone, together with the date the status was last modified.

Accepted token permissions (at least one required): `Zone WAF Write`, `Zone WAF Read`, `Account WAF Write`, `Account WAF Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`waf-content-scanning-get-status.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf content-scan get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/content-upload-scan/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const contentScanning = await client.contentScanning.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(contentScanning.modified);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
content_scanning = client.content_scanning.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(content_scanning.modified)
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
  contentScanning, err := client.ContentScanning.Get(context.TODO(), content_scanning.ContentScanningGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", contentScanning.Modified)
}

```

### Terraform

```terraform
resource "cloudflare_content_scanning" "example_content_scanning" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  value = "enabled"
}

data "cloudflare_content_scanning" "example_content_scanning" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get Content Scanning status response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "modified": "2024-12-02T09:57:23.150259Z",
    "value": "enabled"
  },
  "success": true
}
```

- `errors` (`waf-content-scanning-get-status.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waf-content-scanning-get-status.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-content-scanning-get-status.response.200.errors.message`; string, required)
- `messages` (`waf-content-scanning-get-status.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waf-content-scanning-get-status.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-content-scanning-get-status.response.200.messages.message`; string, required)
- `result` (`waf-content-scanning-get-status.response.200.result`; object, required) — Defines the status for Content Scanning.
  - `modified` (`waf-content-scanning-get-status.response.200.result.modified`; string, optional) — Defines the last modification date (ISO 8601) of the Content Scanning status.
    - example: `"2024-12-02T09:57:23.150259Z"`
  - `value` (`waf-content-scanning-get-status.response.200.result.value`; string, optional) — Defines the status of Content Scanning.
    - example: `"enabled"`
- `success` (`waf-content-scanning-get-status.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get Content Scanning status failure response.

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

- `errors` (`waf-content-scanning-get-status.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":10000,"message":"Authentication error"}]`
- `messages` (`waf-content-scanning-get-status.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waf-content-scanning-get-status.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waf-content-scanning-get-status.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/content-scan/methods/get/index.md
