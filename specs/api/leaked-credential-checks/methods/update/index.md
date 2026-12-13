---
title: "Update the Leaked Credential Checks status for a zone."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update the Leaked Credential Checks status for a zone.

Path: API Reference › Leaked Credential Checks

`POST /zones/{zone_id}/leaked-credential-checks`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/leaked-credential-checks`

Update the Leaked Credential Checks status for the zone, enabling or disabling the detection. While enabled, the detection populates the `cf.waf.credential_check.*` fields, which you can reference in custom rules and rate limiting rules to challenge or block requests carrying compromised credentials.

Accepted token permissions (at least one required): `Zone WAF Write`, `Account WAF Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`waf-product-api-leaked-credentials-set-status.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `enabled` (`waf-product-api-leaked-credentials-set-status.enabled`; boolean, optional) — Determines whether or not Leaked Credential Checks are enabled.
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
cf leaked-credential-checks update
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/leaked-credential-checks \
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

const leakedCredentialCheck = await client.leakedCredentialChecks.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(leakedCredentialCheck.enabled);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
leaked_credential_check = client.leaked_credential_checks.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(leaked_credential_check.enabled)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/leaked_credential_checks"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  leakedCredentialCheck, err := client.LeakedCredentialChecks.New(context.TODO(), leaked_credential_checks.LeakedCredentialCheckNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", leakedCredentialCheck.Enabled)
}

```

### Terraform

```terraform
resource "cloudflare_leaked_credential_check" "example_leaked_credential_check" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  enabled = true
}

# Import an existing cloudflare_leaked_credential_check:
# terraform import cloudflare_leaked_credential_check.example '<zone_id>'
```

## Responses

### 200

Update Leaked Credential Checks status response.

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

- `errors` (`waf-product-api-leaked-credentials-set-status.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waf-product-api-leaked-credentials-set-status.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-product-api-leaked-credentials-set-status.response.200.errors.message`; string, required)
- `messages` (`waf-product-api-leaked-credentials-set-status.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waf-product-api-leaked-credentials-set-status.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-product-api-leaked-credentials-set-status.response.200.messages.message`; string, required)
- `result` (`waf-product-api-leaked-credentials-set-status.response.200.result`; object, required) — Defines the overall status for Leaked Credential Checks.
  - `enabled` (`waf-product-api-leaked-credentials-set-status.response.200.result.enabled`; boolean, optional) — Determines whether or not Leaked Credential Checks are enabled.
    - example: `true`
- `success` (`waf-product-api-leaked-credentials-set-status.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Update Leaked Credential Checks status failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 10100,
      "message": "Unknown error occured, please try again"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`waf-product-api-leaked-credentials-set-status.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":10100,"message":"Unknown error occured, please try again"}]`
- `messages` (`waf-product-api-leaked-credentials-set-status.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waf-product-api-leaked-credentials-set-status.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waf-product-api-leaked-credentials-set-status.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/leaked-credential-checks/methods/update/index.md
