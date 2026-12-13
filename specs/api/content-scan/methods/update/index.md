---
title: "Update the Content Scanning status for a zone."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update the Content Scanning status for a zone.

Path: API Reference › Content Scan

`PUT /zones/{zone_id}/content-upload-scan/settings`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/content-upload-scan/settings`

Update the Content Scanning status by setting the status value to `enabled` or `disabled`. This is equivalent to calling the dedicated enable and disable endpoints.

Accepted token permissions (at least one required): `Zone WAF Write`, `Account WAF Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`waf-content-scanning-update-settings.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Content Scanning settings to update.

- `value` (`waf-content-scanning-update-settings.value`; string, required) — The status value for Content Scanning.
  - one of `"enabled"`, `"disabled"` · example: `"enabled"`

## Example request

```json
{
  "value": "enabled"
}
```

## Code samples

### cf CLI

```cf
cf content-scan update \
    --value <value>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/content-upload-scan/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":"enabled"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const contentScanning = await client.contentScanning.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  value: 'enabled',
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
content_scanning = client.content_scanning.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    value="enabled",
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
  contentScanning, err := client.ContentScanning.New(context.TODO(), content_scanning.ContentScanningNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Value: cloudflare.F(content_scanning.ContentScanningNewParamsValueEnabled),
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
```

## Responses

### 200

Update Content Scanning settings response.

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

- `errors` (`waf-content-scanning-update-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waf-content-scanning-update-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-content-scanning-update-settings.response.200.errors.message`; string, required)
- `messages` (`waf-content-scanning-update-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waf-content-scanning-update-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-content-scanning-update-settings.response.200.messages.message`; string, required)
- `result` (`waf-content-scanning-update-settings.response.200.result`; object, required) — Defines the status for Content Scanning.
  - `modified` (`waf-content-scanning-update-settings.response.200.result.modified`; string, optional) — Defines the last modification date (ISO 8601) of the Content Scanning status.
    - example: `"2024-12-02T09:57:23.150259Z"`
  - `value` (`waf-content-scanning-update-settings.response.200.result.value`; string, optional) — Defines the status of Content Scanning.
    - example: `"enabled"`
- `success` (`waf-content-scanning-update-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Update Content Scanning settings failure response.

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

- `errors` (`waf-content-scanning-update-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":10000,"message":"Authentication error"}]`
- `messages` (`waf-content-scanning-update-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waf-content-scanning-update-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waf-content-scanning-update-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/content-scan/methods/update/index.md
