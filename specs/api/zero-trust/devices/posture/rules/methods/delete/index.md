---
title: "Delete posture rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete posture rule

Path: API Reference › Zero Trust › Devices › Posture › Rules

`DELETE /accounts/{account_id}/devices/posture/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/posture/{rule_id}`

Deletes a device posture rule.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `rule_id` (`device-posture-rules-delete-device-posture-rule.path.rule_id`; string, required) — API UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`device-posture-rules-delete-device-posture-rule.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust devices posture rules delete <rule-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/posture/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const posture = await client.zeroTrust.devices.posture.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '699d98642c564d2e855e9661899b7252' },
);

console.log(posture.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
posture = client.zero_trust.devices.posture.delete(
    rule_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(posture.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  posture, err := client.ZeroTrust.Devices.Posture.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DevicePostureDeleteParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", posture.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_device_posture_rule" "example_zero_trust_device_posture_rule" {
  account_id = "699d98642c564d2e855e9661899b7252"
  name = "Admin Serial Numbers"
  type = "file"
  description = "The rule for admin serial numbers"
  expiration = "1h"
  input = {
    operating_system = "linux"
    path = "/bin/cat"
    exists = true
    sha256 = "https://api.us-2.crowdstrike.com"
    thumbprint = "0aabab210bdb998e9cf45da2c9ce352977ab531c681b74cf1e487be1bbe9fe6e"
  }
  match = [{
    platform = "windows"
  }]
  schedule = "1h"
}

# Import an existing cloudflare_zero_trust_device_posture_rule:
# terraform import cloudflare_zero_trust_device_posture_rule.example '<account_id>/<rule_id>'
```

## Responses

### 200

Delete a device posture rule response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  },
  "success": true
}
```

- `errors` (`device-posture-rules-delete-device-posture-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`device-posture-rules-delete-device-posture-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-posture-rules-delete-device-posture-rule.response.200.errors.message`; string, required)
- `messages` (`device-posture-rules-delete-device-posture-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`device-posture-rules-delete-device-posture-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-posture-rules-delete-device-posture-rule.response.200.messages.message`; string, required)
- `result` (`device-posture-rules-delete-device-posture-rule.response.200.result`; object, required)
  - `id` (`device-posture-rules-delete-device-posture-rule.response.200.result.id`; string, optional) — API UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `success` (`device-posture-rules-delete-device-posture-rule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete a device posture rule response failure.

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

- `errors` (`device-posture-rules-delete-device-posture-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`device-posture-rules-delete-device-posture-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`device-posture-rules-delete-device-posture-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`device-posture-rules-delete-device-posture-rule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/posture/rules/methods/delete/index.md
