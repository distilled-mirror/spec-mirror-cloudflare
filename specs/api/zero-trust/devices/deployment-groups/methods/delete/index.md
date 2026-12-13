---
title: "Delete deployment group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete deployment group

Path: API Reference › Zero Trust › Devices › Deployment Groups

`DELETE /accounts/{account_id}/devices/deployment-groups/{group_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/deployment-groups/{group_id}`

Deletes a deployment group. Associated policies no longer apply and devices stop receiving version targets. This endpoint is in Beta.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete-deployment-group.path.account_id`; string, required)
- `group_id` (`delete-deployment-group.path.group_id`; string, required)

## Code samples

### cf CLI

```cf
cf zero-trust devices deployment-groups delete <group-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/deployment-groups/$GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const deploymentGroup = await client.zeroTrust.devices.deploymentGroups.delete('group_id', {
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
deployment_group = client.zero_trust.devices.deployment_groups.delete(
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
  deploymentGroup, err := client.ZeroTrust.Devices.DeploymentGroups.Delete(
    context.TODO(),
    "group_id",
    zero_trust.DeviceDeploymentGroupDeleteParams{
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

Deletes deployment group response.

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
    "id": "550e8400-e29b-41d4-a716-446655440000"
  },
  "success": true
}
```

- `errors` (`delete-deployment-group.response.200.errors`; array of object, required)
  - `code` (`delete-deployment-group.response.200.errors.code`; integer, required)
  - `message` (`delete-deployment-group.response.200.errors.message`; string, required)
- `messages` (`delete-deployment-group.response.200.messages`; array of object, required)
  - `code` (`delete-deployment-group.response.200.messages.code`; integer, required)
  - `message` (`delete-deployment-group.response.200.messages.message`; string, required)
- `result` (`delete-deployment-group.response.200.result`; object, required)
  - `id` (`delete-deployment-group.response.200.result.id`; string, optional) — The ID of a deleted deployment group.
    - example: `"550e8400-e29b-41d4-a716-446655440000"`
- `success` (`delete-deployment-group.response.200.success`; boolean, required) — Indicates whether the API call was successful.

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

- `errors` (`delete-deployment-group.response.4XX.errors`; array of object, required)
  - `code` (`delete-deployment-group.response.4XX.errors.code`; integer, required)
  - `message` (`delete-deployment-group.response.4XX.errors.message`; string, required)
- `messages` (`delete-deployment-group.response.4XX.messages`; array of object, required)
  - `code` (`delete-deployment-group.response.4XX.messages.code`; integer, required)
  - `message` (`delete-deployment-group.response.4XX.messages.message`; string, required)
- `result` (`delete-deployment-group.response.4XX.result`; object, required, nullable)
- `success` (`delete-deployment-group.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/deployment-groups/methods/delete/index.md
