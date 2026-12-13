---
title: "Get posture integration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get posture integration

Path: API Reference › Zero Trust › Devices › Posture › Integrations

`GET /accounts/{account_id}/devices/posture/integration/{integration_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/posture/integration/{integration_id}`

Fetches details for a single device posture integration.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `integration_id` (`device-posture-integrations-device-posture-integration-details.path.integration_id`; string, required) — API UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`device-posture-integrations-device-posture-integration-details.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust devices posture integrations get <integration-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/posture/integration/$INTEGRATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const integration = await client.zeroTrust.devices.posture.integrations.get(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '699d98642c564d2e855e9661899b7252' },
);

console.log(integration.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
integration = client.zero_trust.devices.posture.integrations.get(
    integration_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(integration.id)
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
  integration, err := client.ZeroTrust.Devices.Posture.Integrations.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DevicePostureIntegrationGetParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", integration.ID)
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

data "cloudflare_zero_trust_device_posture_integration" "example_zero_trust_device_posture_integration" {
  account_id = "699d98642c564d2e855e9661899b7252"
  integration_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
}
```

## Responses

### 200

Get device posture integration details response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "config": {
      "api_url": "https://as123.awmdm.com/API",
      "auth_url": "https://na.uemauth.workspaceone.com/connect/token",
      "client_id": "example client id"
    },
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "interval": "10m",
    "name": "My Workspace One Integration",
    "type": "workspace_one"
  },
  "success": true
}
```

- `errors` (`device-posture-integrations-device-posture-integration-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`device-posture-integrations-device-posture-integration-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-posture-integrations-device-posture-integration-details.response.200.errors.message`; string, required)
- `messages` (`device-posture-integrations-device-posture-integration-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`device-posture-integrations-device-posture-integration-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-posture-integrations-device-posture-integration-details.response.200.messages.message`; string, required)
- `result` (`device-posture-integrations-device-posture-integration-details.response.200.result`; object, required)
  - `config` (`device-posture-integrations-device-posture-integration-details.response.200.result.config`; teams-devices\_config\_response, optional) — The configuration object containing third-party integration information.
    - example: `{"api_url":"https://as123.awmdm.com/API","auth_url":"https://na.uemauth.workspaceone.com/connect/token","client_id":"example client id"}`
    - one of the following:
      - `teams-devices_workspace_one_config_response`
        - `api_url` (`teams-devices_workspace_one_config_response.api_url`; string, required) — The Workspace One API URL provided in the Workspace One Admin Dashboard.
          - example: `"https://as123.awmdm.com/API"`
        - `auth_url` (`teams-devices_workspace_one_config_response.auth_url`; string, required) — The Workspace One Authorization URL depending on your region.
          - example: `"https://na.uemauth.workspaceone.com/connect/token"`
        - `client_id` (`teams-devices_workspace_one_config_response.client_id`; string, required) — The Workspace One client ID provided in the Workspace One Admin Dashboard.
          - example: `"example client id"`
  - `id` (`device-posture-integrations-device-posture-integration-details.response.200.result.id`; string, optional) — API UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `interval` (`device-posture-integrations-device-posture-integration-details.response.200.result.interval`; string, optional) — The interval between each posture check with the third-party API. Use `m` for minutes (e.g. `5m`) and `h` for hours (e.g. `12h`).
    - example: `"10m"`
  - `name` (`device-posture-integrations-device-posture-integration-details.response.200.result.name`; string, optional) — The name of the device posture integration.
    - example: `"My Workspace One Integration"`
  - `type` (`device-posture-integrations-device-posture-integration-details.response.200.result.type`; string, optional) — The type of device posture integration.
    - one of `"workspace_one"`, `"crowdstrike_s2s"`, `"uptycs"`, `"intune"`, `"kolide"`, `"tanium_s2s"`, `"sentinelone_s2s"`, `"custom_s2s"` · example: `"workspace_one"`
- `success` (`device-posture-integrations-device-posture-integration-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get device posture integration details response failure.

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

- `errors` (`device-posture-integrations-device-posture-integration-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`device-posture-integrations-device-posture-integration-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`device-posture-integrations-device-posture-integration-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`device-posture-integrations-device-posture-integration-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/posture/integrations/methods/get/index.md
