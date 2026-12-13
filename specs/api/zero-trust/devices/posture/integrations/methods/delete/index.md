---
title: "Delete posture integration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete posture integration

Path: API Reference › Zero Trust › Devices › Posture › Integrations

`DELETE /accounts/{account_id}/devices/posture/integration/{integration_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/posture/integration/{integration_id}`

Delete a configured device posture integration.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `integration_id` (`device-posture-integrations-delete-device-posture-integration.path.integration_id`; string, required) — API UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`device-posture-integrations-delete-device-posture-integration.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust devices posture integrations delete <integration-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/posture/integration/$INTEGRATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const integration = await client.zeroTrust.devices.posture.integrations.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '699d98642c564d2e855e9661899b7252' },
);

console.log(integration);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
integration = client.zero_trust.devices.posture.integrations.delete(
    integration_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(integration)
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
  integration, err := client.ZeroTrust.Devices.Posture.Integrations.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DevicePostureIntegrationDeleteParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", integration)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_device_posture_integration" "example_zero_trust_device_posture_integration" {
  account_id = "699d98642c564d2e855e9661899b7252"
  config = {
    api_url = "https://as123.awmdm.com/API"
    auth_url = "https://na.uemauth.workspaceone.com/connect/token"
    client_id = "example client id"
    client_secret = "example client secret"
  }
  interval = "10m"
  name = "My Workspace One Integration"
  type = "workspace_one"
}

# Import an existing cloudflare_zero_trust_device_posture_integration:
# terraform import cloudflare_zero_trust_device_posture_integration.example '<account_id>/<integration_id>'
```

## Responses

### 200

Delete a device posture integration response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`device-posture-integrations-delete-device-posture-integration.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`device-posture-integrations-delete-device-posture-integration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-posture-integrations-delete-device-posture-integration.response.200.errors.message`; string, required)
- `messages` (`device-posture-integrations-delete-device-posture-integration.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`device-posture-integrations-delete-device-posture-integration.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-posture-integrations-delete-device-posture-integration.response.200.messages.message`; string, required)
- `result` (`device-posture-integrations-delete-device-posture-integration.response.200.result`; object, required, nullable)
- `success` (`device-posture-integrations-delete-device-posture-integration.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete a device posture integration response failure.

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

- `errors` (`device-posture-integrations-delete-device-posture-integration.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`device-posture-integrations-delete-device-posture-integration.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`device-posture-integrations-delete-device-posture-integration.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`device-posture-integrations-delete-device-posture-integration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/posture/integrations/methods/delete/index.md
