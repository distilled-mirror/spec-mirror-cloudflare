---
title: "Create posture integration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create posture integration

Path: API Reference › Zero Trust › Devices › Posture › Integrations

`POST /accounts/{account_id}/devices/posture/integration`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/posture/integration`

Create a new device posture integration.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`device-posture-integrations-create-device-posture-integration.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `config` (`device-posture-integrations-create-device-posture-integration.config`; one of, required) — The configuration object containing third-party integration information.
  - example: `{"api_url":"https://as123.awmdm.com/API","auth_url":"https://na.uemauth.workspaceone.com/connect/token","client_id":"example client id","client_secret":"example client secret"}`
  - one of the following:
    - `teams-devices_workspace_one_config_request`
      - `api_url` (`teams-devices_workspace_one_config_request.api_url`; string, required) — The Workspace One API URL provided in the Workspace One Admin Dashboard.
        - example: `"https://as123.awmdm.com/API"`
      - `auth_url` (`teams-devices_workspace_one_config_request.auth_url`; string, required) — The Workspace One Authorization URL depending on your region.
        - example: `"https://na.uemauth.workspaceone.com/connect/token"`
      - `client_id` (`teams-devices_workspace_one_config_request.client_id`; string, required) — The Workspace One client ID provided in the Workspace One Admin Dashboard.
        - example: `"example client id"`
      - `client_secret` (`teams-devices_workspace_one_config_request.client_secret`; string, required) — The Workspace One client secret provided in the Workspace One Admin Dashboard.
        - example: `"example client secret"`
    - `teams-devices_crowdstrike_config_request`
      - `api_url` (`teams-devices_crowdstrike_config_request.api_url`; string, required) — The Crowdstrike API URL.
        - example: `"https://api.us-2.crowdstrike.com"`
      - `client_id` (`teams-devices_crowdstrike_config_request.client_id`; string, required) — The Crowdstrike client ID.
        - example: `"example client id"`
      - `client_secret` (`teams-devices_crowdstrike_config_request.client_secret`; string, required) — The Crowdstrike client secret.
        - example: `"example client secret"`
      - `customer_id` (`teams-devices_crowdstrike_config_request.customer_id`; string, required) — The Crowdstrike customer ID.
        - example: `"example customer id"`
    - `teams-devices_uptycs_config_request`
      - `api_url` (`teams-devices_uptycs_config_request.api_url`; string, required) — The Uptycs API URL.
        - example: `"rnd.uptycs.io"`
      - `client_key` (`teams-devices_uptycs_config_request.client_key`; string, required) — The Uptycs client secret.
        - example: `"example client key"`
      - `client_secret` (`teams-devices_uptycs_config_request.client_secret`; string, required) — The Uptycs client secret.
        - example: `"example client secret"`
      - `customer_id` (`teams-devices_uptycs_config_request.customer_id`; string, required) — The Uptycs customer ID.
        - example: `"example customer id"`
    - `teams-devices_intune_config_request`
      - `client_id` (`teams-devices_intune_config_request.client_id`; string, required) — The Intune client ID.
        - example: `"example client id"`
      - `client_secret` (`teams-devices_intune_config_request.client_secret`; string, required) — The Intune client secret.
        - example: `"example client secret"`
      - `customer_id` (`teams-devices_intune_config_request.customer_id`; string, required) — The Intune customer ID.
        - example: `"example customer id"`
    - `teams-devices_kolide_config_request`
      - `client_id` (`teams-devices_kolide_config_request.client_id`; string, required) — The Kolide client ID.
        - example: `"example client id"`
      - `client_secret` (`teams-devices_kolide_config_request.client_secret`; string, required) — The Kolide client secret.
        - example: `"example client secret"`
    - `teams-devices_tanium_config_request`
      - `api_url` (`teams-devices_tanium_config_request.api_url`; string, required) — The Tanium API URL.
        - example: `"https://dummy-tanium-api.cloudflare.com/plugin/products/gateway/graphql"`
      - `client_secret` (`teams-devices_tanium_config_request.client_secret`; string, required) — The Tanium client secret.
        - example: `"example client secret"`
      - `access_client_id` (`teams-devices_tanium_config_request.access_client_id`; string, optional) — If present, this id will be passed in the `CF-Access-Client-ID` header when hitting the `api_url`.
        - example: `"88bf3b6d86161464f6509f7219099e57.access"`
      - `access_client_secret` (`teams-devices_tanium_config_request.access_client_secret`; string, optional) — If present, this secret will be passed in the `CF-Access-Client-Secret` header when hitting the `api_url`.
        - example: `"bdd31cbc4dec990953e39163fbbb194c93313ca9f0a6e420346af9d326b1d2a5"`
    - `teams-devices_sentinelone_s2s_config_request`
      - `api_url` (`teams-devices_sentinelone_s2s_config_request.api_url`; string, required) — The SentinelOne S2S API URL.
        - example: `"https://example.sentinelone.net"`
      - `client_secret` (`teams-devices_sentinelone_s2s_config_request.client_secret`; string, required) — The SentinelOne S2S client secret.
        - example: `"example client secret"`
    - `teams-devices_custom_s2s_config_request`
      - `access_client_id` (`teams-devices_custom_s2s_config_request.access_client_id`; string, required) — This id will be passed in the `CF-Access-Client-ID` header when hitting the `api_url`.
        - example: `"88bf3b6d86161464f6509f7219099e57.access"`
      - `access_client_secret` (`teams-devices_custom_s2s_config_request.access_client_secret`; string, required) — This secret will be passed in the `CF-Access-Client-Secret` header when hitting the `api_url`.
        - example: `"bdd31cbc4dec990953e39163fbbb194c93313ca9f0a6e420346af9d326b1d2a5"`
      - `api_url` (`teams-devices_custom_s2s_config_request.api_url`; string, required) — The Custom Device Posture Integration API URL.
        - example: `"https://example.custom-s2s.com"`
- `interval` (`device-posture-integrations-create-device-posture-integration.interval`; string, required) — The interval between each posture check with the third-party API. Use `m` for minutes (e.g. `5m`) and `h` for hours (e.g. `12h`).
  - example: `"10m"`
- `name` (`device-posture-integrations-create-device-posture-integration.name`; string, required) — The name of the device posture integration.
  - example: `"My Workspace One Integration"`
- `type` (`device-posture-integrations-create-device-posture-integration.type`; string, required) — The type of device posture integration.
  - one of `"workspace_one"`, `"crowdstrike_s2s"`, `"uptycs"`, `"intune"`, `"kolide"`, `"tanium_s2s"`, `"sentinelone_s2s"`, `"custom_s2s"` · example: `"workspace_one"`

## Example request

```json
{
  "config": {
    "api_url": "https://as123.awmdm.com/API",
    "auth_url": "https://na.uemauth.workspaceone.com/connect/token",
    "client_id": "example client id",
    "client_secret": "example client secret"
  },
  "interval": "10m",
  "name": "My Workspace One Integration",
  "type": "workspace_one"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust devices posture integrations create \
    --interval <interval> \
    --name <name> \
    --type <type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/posture/integration \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"config":{"api_url":"https://as123.awmdm.com/API","auth_url":"https://na.uemauth.workspaceone.com/connect/token","client_id":"example client id","client_secret":"example client secret"},"interval":"10m","name":"My Workspace One Integration","type":"workspace_one"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const integration = await client.zeroTrust.devices.posture.integrations.create({
  account_id: '699d98642c564d2e855e9661899b7252',
  config: {
    api_url: 'https://as123.awmdm.com/API',
    auth_url: 'https://na.uemauth.workspaceone.com/connect/token',
    client_id: 'example client id',
    client_secret: 'example client secret',
  },
  interval: '10m',
  name: 'My Workspace One Integration',
  type: 'workspace_one',
});

console.log(integration.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
integration = client.zero_trust.devices.posture.integrations.create(
    account_id="699d98642c564d2e855e9661899b7252",
    config={
        "api_url": "https://as123.awmdm.com/API",
        "auth_url": "https://na.uemauth.workspaceone.com/connect/token",
        "client_id": "example client id",
        "client_secret": "example client secret",
    },
    interval="10m",
    name="My Workspace One Integration",
    type="workspace_one",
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
  integration, err := client.ZeroTrust.Devices.Posture.Integrations.New(context.TODO(), zero_trust.DevicePostureIntegrationNewParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    Config: cloudflare.F[zero_trust.DevicePostureIntegrationNewParamsConfigUnion](zero_trust.DevicePostureIntegrationNewParamsConfigTeamsDevicesWorkspaceOneConfigRequest{
      APIURL: cloudflare.F("https://as123.awmdm.com/API"),
      AuthURL: cloudflare.F("https://na.uemauth.workspaceone.com/connect/token"),
      ClientID: cloudflare.F("example client id"),
      ClientSecret: cloudflare.F("example client secret"),
    }),
    Interval: cloudflare.F("10m"),
    Name: cloudflare.F("My Workspace One Integration"),
    Type: cloudflare.F(zero_trust.DevicePostureIntegrationNewParamsTypeWorkspaceOne),
  })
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
```

## Responses

### 200

Create a device posture integration response.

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

- `errors` (`device-posture-integrations-create-device-posture-integration.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`device-posture-integrations-create-device-posture-integration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-posture-integrations-create-device-posture-integration.response.200.errors.message`; string, required)
- `messages` (`device-posture-integrations-create-device-posture-integration.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`device-posture-integrations-create-device-posture-integration.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-posture-integrations-create-device-posture-integration.response.200.messages.message`; string, required)
- `result` (`device-posture-integrations-create-device-posture-integration.response.200.result`; object, required)
  - `config` (`device-posture-integrations-create-device-posture-integration.response.200.result.config`; teams-devices\_config\_response, optional) — The configuration object containing third-party integration information.
    - example: `{"api_url":"https://as123.awmdm.com/API","auth_url":"https://na.uemauth.workspaceone.com/connect/token","client_id":"example client id"}`
    - one of the following:
      - `teams-devices_workspace_one_config_response`
        - `api_url` (`teams-devices_workspace_one_config_response.api_url`; string, required) — The Workspace One API URL provided in the Workspace One Admin Dashboard.
          - example: `"https://as123.awmdm.com/API"`
        - `auth_url` (`teams-devices_workspace_one_config_response.auth_url`; string, required) — The Workspace One Authorization URL depending on your region.
          - example: `"https://na.uemauth.workspaceone.com/connect/token"`
        - `client_id` (`teams-devices_workspace_one_config_response.client_id`; string, required) — The Workspace One client ID provided in the Workspace One Admin Dashboard.
          - example: `"example client id"`
  - `id` (`device-posture-integrations-create-device-posture-integration.response.200.result.id`; string, optional) — API UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `interval` (`device-posture-integrations-create-device-posture-integration.response.200.result.interval`; string, optional) — The interval between each posture check with the third-party API. Use `m` for minutes (e.g. `5m`) and `h` for hours (e.g. `12h`).
    - example: `"10m"`
  - `name` (`device-posture-integrations-create-device-posture-integration.response.200.result.name`; string, optional) — The name of the device posture integration.
    - example: `"My Workspace One Integration"`
  - `type` (`device-posture-integrations-create-device-posture-integration.response.200.result.type`; string, optional) — The type of device posture integration.
    - one of `"workspace_one"`, `"crowdstrike_s2s"`, `"uptycs"`, `"intune"`, `"kolide"`, `"tanium_s2s"`, `"sentinelone_s2s"`, `"custom_s2s"` · example: `"workspace_one"`
- `success` (`device-posture-integrations-create-device-posture-integration.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Create a device posture integration response failure.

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

- `errors` (`device-posture-integrations-create-device-posture-integration.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`device-posture-integrations-create-device-posture-integration.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`device-posture-integrations-create-device-posture-integration.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`device-posture-integrations-create-device-posture-integration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/posture/integrations/methods/create/index.md
