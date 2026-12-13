---
title: "Create Content Scanning custom expressions for a zone."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Content Scanning custom expressions for a zone.

Path: API Reference › Content Scan › Expressions

`POST /zones/{zone_id}/content-upload-scan/payloads`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/content-upload-scan/payloads`

Create one or more Content Scanning custom expressions, appending them to the existing list of the zone, and return the updated list. Each expression reaches content objects the scanner cannot find automatically, for example `lookup_json_string(http.request.body.raw, "file")`.

Accepted token permissions (at least one required): `Zone WAF Write`, `Account WAF Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`waf-content-scanning-add-custom-scan-expressions.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Array of Content Scanning custom expressions to create.

- `payload` (`waf-content-scanning-add-custom-scan-expressions.payload`; string, required) — Defines the custom content extraction expression used to reach content objects in the request.
  - example: `"lookup_json_string(http.request.body.raw, \"file\")"`

## Example request

```json
[
  {
    "payload": "lookup_json_string(http.request.body.raw, \"file\")"
  }
]
```

## Code samples

### cf CLI

```cf
cf content-scan expressions create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/content-upload-scan/payloads \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"payload":"lookup_json_string(http.request.body.raw, \"file\")"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const payloadCreateResponse of client.contentScanning.payloads.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  body: [{ payload: 'lookup_json_string(http.request.body.raw, "file")' }],
})) {
  console.log(payloadCreateResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.content_scanning.payloads.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    body=[{
        "payload": "lookup_json_string(http.request.body.raw, \"file\")"
    }],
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
  "github.com/cloudflare/cloudflare-go/content_scanning"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ContentScanning.Payloads.New(context.TODO(), content_scanning.PayloadNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Body: []content_scanning.PayloadNewParamsBody{content_scanning.PayloadNewParamsBody{
      Payload: cloudflare.F(`lookup_json_string(http.request.body.raw, "file")`),
    }},
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
resource "cloudflare_content_scanning_expression" "example_content_scanning_expression" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  body = [{
    payload = "lookup_json_string(http.request.body.raw, \"file\")"
  }]
}
```

## Responses

### 200

Create Content Scanning custom expressions response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "id": "a350a054caa840c9becd89c3b4f0195b",
      "payload": "lookup_json_string(http.request.body.raw, \"file\")"
    }
  ],
  "success": true
}
```

- `errors` (`waf-content-scanning-add-custom-scan-expressions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waf-content-scanning-add-custom-scan-expressions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-content-scanning-add-custom-scan-expressions.response.200.errors.message`; string, required)
- `messages` (`waf-content-scanning-add-custom-scan-expressions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waf-content-scanning-add-custom-scan-expressions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-content-scanning-add-custom-scan-expressions.response.200.messages.message`; string, required)
- `result` (`waf-content-scanning-add-custom-scan-expressions.response.200.result`; array of object, required)
  - `id` (`waf-content-scanning-add-custom-scan-expressions.response.200.result.id`; string, optional) — Defines the unique ID for this Content Scanning custom expression.
    - maxLength: `32` · example: `"a350a054caa840c9becd89c3b4f0195b"`
  - `payload` (`waf-content-scanning-add-custom-scan-expressions.response.200.result.payload`; string, optional) — Defines the custom content extraction expression used to reach content objects in the request.
    - example: `"lookup_json_string(http.request.body.raw, \"file\")"`
- `success` (`waf-content-scanning-add-custom-scan-expressions.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Create Content Scanning custom expressions failure response.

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

- `errors` (`waf-content-scanning-add-custom-scan-expressions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":10000,"message":"Authentication error"}]`
- `messages` (`waf-content-scanning-add-custom-scan-expressions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waf-content-scanning-add-custom-scan-expressions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waf-content-scanning-add-custom-scan-expressions.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/content-scan/expressions/methods/create/index.md
