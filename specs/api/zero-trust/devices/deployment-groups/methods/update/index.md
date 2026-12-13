---
title: "Update deployment group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update deployment group

Path: API Reference › Zero Trust › Devices › Deployment Groups

`PATCH /accounts/{account_id}/devices/deployment-groups/{group_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/deployment-groups/{group_id}`

Updates a deployment group. Returns 409 if any newly added policy IDs already belong to another deployment group. This endpoint is in Beta.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`update-deployment-group.path.account_id`; string, required)
- `group_id` (`update-deployment-group.path.group_id`; string, required)

## Request body

_Required._

- `name` (`update-deployment-group.name`; string, optional) — A user-friendly name for the deployment group.
  - maxLength: `255` · minLength: `1` · example: `"Engineering Ring 0"`
- `policy_ids` (`update-deployment-group.policy_ids`; array of string, optional) — Replaces the entire list of policy IDs.
- `version_config` (`update-deployment-group.version_config`; array of object, optional) — Replaces the entire version_config array.
  - `target_environment` (`update-deployment-group.version_config.target_environment`; string, required, nullable) — The target environment for the client version (e.g., windows, macos).
    - example: `"windows"`
  - `version` (`update-deployment-group.version_config.version`; string, required) — The specific client version to deploy.
    - example: `"2026.6.234.0"`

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
cf zero-trust devices deployment-groups update <group-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/deployment-groups/$GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Engineering Ring 0"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const deploymentGroup = await client.zeroTrust.devices.deploymentGroups.edit('group_id', {
  account_id: 'account_id',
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
deployment_group = client.zero_trust.devices.deployment_groups.edit(
    group_id="group_id",
    account_id="account_id",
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
  deploymentGroup, err := client.ZeroTrust.Devices.DeploymentGroups.Edit(
    context.TODO(),
    "group_id",
    zero_trust.DeviceDeploymentGroupEditParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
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

Updates deployment group response.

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

- `errors` (`update-deployment-group.response.200.errors`; array of object, required)
  - `code` (`update-deployment-group.response.200.errors.code`; integer, required)
  - `message` (`update-deployment-group.response.200.errors.message`; string, required)
- `messages` (`update-deployment-group.response.200.messages`; array of object, required)
  - `code` (`update-deployment-group.response.200.messages.code`; integer, required)
  - `message` (`update-deployment-group.response.200.messages.message`; string, required)
- `result` (`update-deployment-group.response.200.result`; object, required)
  - `created_at` (`update-deployment-group.response.200.result.created_at`; string, required) — The RFC3339Nano timestamp when the deployment group was created.
    - example: `"2026-02-14T13:17:00.123456789Z"`
  - `id` (`update-deployment-group.response.200.result.id`; string, required) — The ID of the deployment group.
    - example: `"550e8400-e29b-41d4-a716-446655440000"`
  - `name` (`update-deployment-group.response.200.result.name`; string, required) — A user-friendly name for the deployment group.
    - maxLength: `255` · minLength: `1` · example: `"Engineering Ring 0"`
  - `updated_at` (`update-deployment-group.response.200.result.updated_at`; string, required) — The RFC3339Nano timestamp when the deployment group was last updated.
    - example: `"2026-02-14T13:17:00.123456789Z"`
  - `version_config` (`update-deployment-group.response.200.result.version_config`; array of object, required) — Contains version configurations for different target environments.
    - `target_environment` (`update-deployment-group.response.200.result.version_config.target_environment`; string, required, nullable) — The target environment for the client version (e.g., windows, macos).
      - example: `"windows"`
    - `version` (`update-deployment-group.response.200.result.version_config.version`; string, required) — The specific client version to deploy.
      - example: `"2026.6.234.0"`
  - `policy_ids` (`update-deployment-group.response.200.result.policy_ids`; array of string, optional, nullable) — Contains a list of policy IDs assigned to this deployment group.
    - example: `["policy-uuid-1","policy-uuid-2"]`
- `success` (`update-deployment-group.response.200.success`; boolean, required) — Indicates whether the API call was successful.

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

- `errors` (`update-deployment-group.response.4XX.errors`; array of object, required)
  - `code` (`update-deployment-group.response.4XX.errors.code`; integer, required)
  - `message` (`update-deployment-group.response.4XX.errors.message`; string, required)
- `messages` (`update-deployment-group.response.4XX.messages`; array of object, required)
  - `code` (`update-deployment-group.response.4XX.messages.code`; integer, required)
  - `message` (`update-deployment-group.response.4XX.messages.message`; string, required)
- `result` (`update-deployment-group.response.4XX.result`; object, required, nullable)
- `success` (`update-deployment-group.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/deployment-groups/methods/update/index.md
