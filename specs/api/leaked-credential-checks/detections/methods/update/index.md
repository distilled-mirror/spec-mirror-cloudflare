---
title: "Update a custom detection location of a zone."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a custom detection location of a zone.

Path: API Reference › Leaked Credential Checks › Detections

`PUT /zones/{zone_id}/leaked-credential-checks/detections/{detection_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/leaked-credential-checks/detections/{detection_id}`

Update the username and password expressions of an existing detection location, identified by its detection ID. Both expressions are overwritten, so omitting the password expression clears it.

Accepted token permissions (at least one required): `Zone WAF Write`, `Account WAF Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`waf-product-api-leaked-credentials-update-detection.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `detection_id` (`waf-product-api-leaked-credentials-update-detection.path.detection_id`; string, required) — Defines the unique ID for this custom detection.
  - maxLength: `32` · example: `"18a14bafaa8eb1df04ce683ec18c765e"`

## Request body

_Required._

- `password` (`waf-product-api-leaked-credentials-update-detection.password`; string, optional) — Defines ehe ruleset expression to use in matching the password in a request.
  - example: `"lookup_json_string(http.request.body.raw, \"secret\")"`
- `username` (`waf-product-api-leaked-credentials-update-detection.username`; string, optional) — Defines the ruleset expression to use in matching the username in a request.
  - example: `"lookup_json_string(http.request.body.raw, \"user\")"`

## Example request

```json
{
  "id": "18a14bafaa8eb1df04ce683ec18c765e",
  "password": "lookup_json_string(http.request.body.raw, \"secret\")",
  "username": "lookup_json_string(http.request.body.raw, \"user\")"
}
```

## Code samples

### cf CLI

```cf
cf leaked-credential-checks detections update <detection-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/leaked-credential-checks/detections/$DETECTION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"id":"18a14bafaa8eb1df04ce683ec18c765e","password":"lookup_json_string(http.request.body.raw, \"secret\")","username":"lookup_json_string(http.request.body.raw, \"user\")"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const detection = await client.leakedCredentialChecks.detections.update(
  '18a14bafaa8eb1df04ce683ec18c765e',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(detection.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
detection = client.leaked_credential_checks.detections.update(
    detection_id="18a14bafaa8eb1df04ce683ec18c765e",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(detection.id)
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
  detection, err := client.LeakedCredentialChecks.Detections.Update(
    context.TODO(),
    "18a14bafaa8eb1df04ce683ec18c765e",
    leaked_credential_checks.DetectionUpdateParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", detection.ID)
}

```

### Terraform

```terraform
resource "cloudflare_leaked_credential_check_rule" "example_leaked_credential_check_rule" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  password = "lookup_json_string(http.request.body.raw, \"secret\")"
  username = "lookup_json_string(http.request.body.raw, \"user\")"
}

# Import an existing cloudflare_leaked_credential_check_rule:
# terraform import cloudflare_leaked_credential_check_rule.example '<zone_id>/<detection_id>'
```

## Responses

### 200

Update Leaked Credential Checks custom detection location response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "18a14bafaa8eb1df04ce683ec18c765e",
    "password": "lookup_json_string(http.request.body.raw, \"secret\")",
    "username": "lookup_json_string(http.request.body.raw, \"user\")"
  },
  "success": true
}
```

- `errors` (`waf-product-api-leaked-credentials-update-detection.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waf-product-api-leaked-credentials-update-detection.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-product-api-leaked-credentials-update-detection.response.200.errors.message`; string, required)
- `messages` (`waf-product-api-leaked-credentials-update-detection.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waf-product-api-leaked-credentials-update-detection.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-product-api-leaked-credentials-update-detection.response.200.messages.message`; string, required)
- `result` (`waf-product-api-leaked-credentials-update-detection.response.200.result`; object, required) — Defines a custom set of username/password expressions to match Leaked Credential Checks on.
  - `id` (`waf-product-api-leaked-credentials-update-detection.response.200.result.id`; string, optional) — Defines the unique ID for this custom detection.
    - maxLength: `32` · example: `"18a14bafaa8eb1df04ce683ec18c765e"`
  - `password` (`waf-product-api-leaked-credentials-update-detection.response.200.result.password`; string, optional) — Defines ehe ruleset expression to use in matching the password in a request.
    - example: `"lookup_json_string(http.request.body.raw, \"secret\")"`
  - `username` (`waf-product-api-leaked-credentials-update-detection.response.200.result.username`; string, optional) — Defines the ruleset expression to use in matching the username in a request.
    - example: `"lookup_json_string(http.request.body.raw, \"user\")"`
- `success` (`waf-product-api-leaked-credentials-update-detection.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Update Leaked Credential Checks custom detection location failure response.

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

- `errors` (`waf-product-api-leaked-credentials-update-detection.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":10100,"message":"Unknown error occured, please try again"}]`
- `messages` (`waf-product-api-leaked-credentials-update-detection.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waf-product-api-leaked-credentials-update-detection.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waf-product-api-leaked-credentials-update-detection.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/leaked-credential-checks/detections/methods/update/index.md
