---
title: "List posture integrations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List posture integrations

Path: API Reference › Zero Trust › Devices › Posture › Integrations

`GET /accounts/{account_id}/devices/posture/integration`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/posture/integration`

Fetches the list of device posture integrations for an account.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`device-posture-integrations-list-device-posture-integrations.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust devices posture integrations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/posture/integration \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const integration of client.zeroTrust.devices.posture.integrations.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(integration.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.devices.posture.integrations.list(
    account_id="699d98642c564d2e855e9661899b7252",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Devices.Posture.Integrations.List(context.TODO(), zero_trust.DevicePostureIntegrationListParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_device_posture_integrations" "example_zero_trust_device_posture_integrations" {
  account_id = "699d98642c564d2e855e9661899b7252"
}
```

## Responses

### 200

List your device posture integrations response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "config": {
        "api_url": "https://as123.awmdm.com/API",
        "auth_url": "https://na.uemauth.workspaceone.com/connect/token",
        "client_id": "example client id"
      },
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "interval": "10m",
      "name": "My Workspace One Integration",
      "type": "workspace_one"
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`device-posture-integrations-list-device-posture-integrations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`device-posture-integrations-list-device-posture-integrations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-posture-integrations-list-device-posture-integrations.response.200.errors.message`; string, required)
- `messages` (`device-posture-integrations-list-device-posture-integrations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`device-posture-integrations-list-device-posture-integrations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-posture-integrations-list-device-posture-integrations.response.200.messages.message`; string, required)
- `result` (`device-posture-integrations-list-device-posture-integrations.response.200.result`; array of object, required)
  - `config` (`device-posture-integrations-list-device-posture-integrations.response.200.result.config`; teams-devices\_config\_response, optional) — The configuration object containing third-party integration information.
    - example: `{"api_url":"https://as123.awmdm.com/API","auth_url":"https://na.uemauth.workspaceone.com/connect/token","client_id":"example client id"}`
    - one of the following:
      - `teams-devices_workspace_one_config_response`
        - `api_url` (`teams-devices_workspace_one_config_response.api_url`; string, required) — The Workspace One API URL provided in the Workspace One Admin Dashboard.
          - example: `"https://as123.awmdm.com/API"`
        - `auth_url` (`teams-devices_workspace_one_config_response.auth_url`; string, required) — The Workspace One Authorization URL depending on your region.
          - example: `"https://na.uemauth.workspaceone.com/connect/token"`
        - `client_id` (`teams-devices_workspace_one_config_response.client_id`; string, required) — The Workspace One client ID provided in the Workspace One Admin Dashboard.
          - example: `"example client id"`
  - `id` (`device-posture-integrations-list-device-posture-integrations.response.200.result.id`; string, optional) — API UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `interval` (`device-posture-integrations-list-device-posture-integrations.response.200.result.interval`; string, optional) — The interval between each posture check with the third-party API. Use `m` for minutes (e.g. `5m`) and `h` for hours (e.g. `12h`).
    - example: `"10m"`
  - `name` (`device-posture-integrations-list-device-posture-integrations.response.200.result.name`; string, optional) — The name of the device posture integration.
    - example: `"My Workspace One Integration"`
  - `type` (`device-posture-integrations-list-device-posture-integrations.response.200.result.type`; string, optional) — The type of device posture integration.
    - one of `"workspace_one"`, `"crowdstrike_s2s"`, `"uptycs"`, `"intune"`, `"kolide"`, `"tanium_s2s"`, `"sentinelone_s2s"`, `"custom_s2s"` · example: `"workspace_one"`
- `success` (`device-posture-integrations-list-device-posture-integrations.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`device-posture-integrations-list-device-posture-integrations.response.200.result_info`; object, optional)
  - `count` (`device-posture-integrations-list-device-posture-integrations.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`device-posture-integrations-list-device-posture-integrations.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`device-posture-integrations-list-device-posture-integrations.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`device-posture-integrations-list-device-posture-integrations.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

List your device posture integrations response failure.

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

- `errors` (`device-posture-integrations-list-device-posture-integrations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`device-posture-integrations-list-device-posture-integrations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`device-posture-integrations-list-device-posture-integrations.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`device-posture-integrations-list-device-posture-integrations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/posture/integrations/methods/list/index.md
