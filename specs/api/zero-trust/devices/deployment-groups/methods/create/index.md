---
title: "Create deployment group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create deployment group

Path: API Reference › Zero Trust › Devices › Deployment Groups

`POST /accounts/{account_id}/devices/deployment-groups`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/deployment-groups`

Creates a new deployment group. Policy IDs must be unique across all deployment groups. This endpoint is in Beta.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`create-deployment-group.path.account_id`; string, required)

## Request body

_Required._

- `name` (`create-deployment-group.name`; string, required) — A user-friendly name for the deployment group.
  - maxLength: `255` · minLength: `1` · example: `"Engineering Ring 0"`
- `version_config` (`create-deployment-group.version_config`; array of object, required) — Contains at least one version configuration.
  - `target_environment` (`create-deployment-group.version_config.target_environment`; string, required, nullable) — The target environment for the client version (e.g., windows, macos).
    - example: `"windows"`
  - `version` (`create-deployment-group.version_config.version`; string, required) — The specific client version to deploy.
    - example: `"2026.6.234.0"`
- `policy_ids` (`create-deployment-group.policy_ids`; array of string, optional) — Contains an optional list of policy IDs assigned to a group.

## Example request

```json
{
  "name": "Engineering Ring 0",
  "policy_ids": [
    "string"
  ],
  "version_config": [
    {
      "target_environment": "windows",
      "version": "2026.6.234.0"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust devices deployment-groups create \
    --name <name> \
    --version-config <version-config>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/deployment-groups \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Engineering Ring 0","version_config":[{"target_environment":"windows","version":"2026.6.234.0"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const deploymentGroup = await client.zeroTrust.devices.deploymentGroups.create({
  account_id: 'account_id',
  name: 'Engineering Ring 0',
  version_config: [{ target_environment: 'windows', version: '2026.6.234.0' }],
});

console.log(deploymentGroup.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
deployment_group = client.zero_trust.devices.deployment_groups.create(
    account_id="account_id",
    name="Engineering Ring 0",
    version_config=[{
        "target_environment": "windows",
        "version": "2026.6.234.0",
    }],
)
print(deployment_group.id)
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
  deploymentGroup, err := client.ZeroTrust.Devices.DeploymentGroups.New(context.TODO(), zero_trust.DeviceDeploymentGroupNewParams{
    AccountID: cloudflare.F("account_id"),
    Name: cloudflare.F("Engineering Ring 0"),
    VersionConfig: cloudflare.F([]zero_trust.DeviceDeploymentGroupNewParamsVersionConfig{zero_trust.DeviceDeploymentGroupNewParamsVersionConfig{
      TargetEnvironment: cloudflare.F("windows"),
      Version: cloudflare.F("2026.6.234.0"),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", deploymentGroup.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_device_deployment_groups" "example_zero_trust_device_deployment_groups" {
  account_id = "account_id"
  name = "Engineering Ring 0"
  version_config = [{
    target_environment = "windows"
    version = "2026.6.234.0"
  }]
  policy_ids = ["string"]
}

# Import an existing cloudflare_zero_trust_device_deployment_groups:
# terraform import cloudflare_zero_trust_device_deployment_groups.example '<account_id>/<group_id>'
```

## Responses

### 200

Creates deployment group response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "created_at": "2026-02-14T13:17:00.123456789Z",
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Engineering Ring 0",
    "policy_ids": [
      "policy-uuid-1",
      "policy-uuid-2"
    ],
    "updated_at": "2026-02-14T13:17:00.123456789Z",
    "version_config": [
      {
        "target_environment": "windows",
        "version": "2026.6.234.0"
      }
    ]
  },
  "success": true
}
```

- `errors` (`create-deployment-group.response.200.errors`; array of object, required)
  - `code` (`create-deployment-group.response.200.errors.code`; integer, required)
  - `message` (`create-deployment-group.response.200.errors.message`; string, required)
- `messages` (`create-deployment-group.response.200.messages`; array of object, required)
  - `code` (`create-deployment-group.response.200.messages.code`; integer, required)
  - `message` (`create-deployment-group.response.200.messages.message`; string, required)
- `result` (`create-deployment-group.response.200.result`; object, required)
  - `created_at` (`create-deployment-group.response.200.result.created_at`; string, required) — The RFC3339Nano timestamp when the deployment group was created.
    - example: `"2026-02-14T13:17:00.123456789Z"`
  - `id` (`create-deployment-group.response.200.result.id`; string, required) — The ID of the deployment group.
    - example: `"550e8400-e29b-41d4-a716-446655440000"`
  - `name` (`create-deployment-group.response.200.result.name`; string, required) — A user-friendly name for the deployment group.
    - maxLength: `255` · minLength: `1` · example: `"Engineering Ring 0"`
  - `updated_at` (`create-deployment-group.response.200.result.updated_at`; string, required) — The RFC3339Nano timestamp when the deployment group was last updated.
    - example: `"2026-02-14T13:17:00.123456789Z"`
  - `version_config` (`create-deployment-group.response.200.result.version_config`; array of object, required) — Contains version configurations for different target environments.
    - `target_environment` (`create-deployment-group.response.200.result.version_config.target_environment`; string, required, nullable) — The target environment for the client version (e.g., windows, macos).
      - example: `"windows"`
    - `version` (`create-deployment-group.response.200.result.version_config.version`; string, required) — The specific client version to deploy.
      - example: `"2026.6.234.0"`
  - `policy_ids` (`create-deployment-group.response.200.result.policy_ids`; array of string, optional, nullable) — Contains a list of policy IDs assigned to this deployment group.
    - example: `["policy-uuid-1","policy-uuid-2"]`
- `success` (`create-deployment-group.response.200.success`; boolean, required) — Indicates whether the API call was successful.

### 4XX

Client error response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`create-deployment-group.response.4XX.errors`; array of object, required)
  - `code` (`create-deployment-group.response.4XX.errors.code`; integer, required)
  - `message` (`create-deployment-group.response.4XX.errors.message`; string, required)
- `messages` (`create-deployment-group.response.4XX.messages`; array of object, required)
  - `code` (`create-deployment-group.response.4XX.messages.code`; integer, required)
  - `message` (`create-deployment-group.response.4XX.messages.message`; string, required)
- `result` (`create-deployment-group.response.4XX.result`; object, required, nullable)
- `success` (`create-deployment-group.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/deployment-groups/methods/create/index.md
