---
title: "Update the AI Security for Apps status for a zone."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update the AI Security for Apps status for a zone.

Path: API Reference › AI Security

`PUT /zones/{zone_id}/ai-security/settings`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/ai-security/settings`

Update the AI Security for Apps status for the zone, enabling or disabling the detection. The detection results are exposed as `cf.llm.prompt.*` fields for use in custom rules and rate limiting rules; changes can take up to a minute to propagate.

Accepted token permissions (at least one required): `Firewall for AI Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`ai-security-settings-put.path.zone_id`; string, required) — Defines the zone.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `enabled` (`ai-security-settings-put.enabled`; boolean, optional) — Whether AI Security for Apps is enabled on the zone.
  - example: `true`

## Example request

```json
{
  "enabled": true
}
```

## Code samples

### cf CLI

```cf
cf ai-security update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/ai-security/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const aiSecurity = await client.aiSecurity.update({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(aiSecurity.enabled);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
ai_security = client.ai_security.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(ai_security.enabled)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai_security"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  aiSecurity, err := client.AISecurity.Update(context.TODO(), ai_security.AISecurityUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", aiSecurity.Enabled)
}

```

### Terraform

```terraform
resource "cloudflare_ai_security" "example_ai_security" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  enabled = true
}

# Import an existing cloudflare_ai_security:
# terraform import cloudflare_ai_security.example '<zone_id>'
```

## Responses

### 200

Update AI Security for Apps status response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "enabled": true
  },
  "success": true
}
```

- `errors` (`ai-security-settings-put.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ai-security-settings-put.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-security-settings-put.response.200.errors.message`; string, required)
- `messages` (`ai-security-settings-put.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ai-security-settings-put.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ai-security-settings-put.response.200.messages.message`; string, required)
- `result` (`ai-security-settings-put.response.200.result`; object, required) — AI Security for Apps enablement status for a zone.
  - `enabled` (`ai-security-settings-put.response.200.result.enabled`; boolean, optional) — Whether AI Security for Apps is enabled on the zone.
    - example: `true`
- `success` (`ai-security-settings-put.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Update AI Security for Apps status failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 13900,
      "message": "internal server error"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`ai-security-settings-put.response.4XX.errors`; array of object, required)
  - example: `[{"code":13900,"message":"internal server error"}]`
- `messages` (`ai-security-settings-put.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ai-security-settings-put.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ai-security-settings-put.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-security/methods/update/index.md
