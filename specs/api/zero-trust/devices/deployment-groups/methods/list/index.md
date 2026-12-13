---
title: "List deployment groups"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List deployment groups

Path: API Reference › Zero Trust › Devices › Deployment Groups

`GET /accounts/{account_id}/devices/deployment-groups`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/deployment-groups`

Lists all deployment groups for an account. Use deployment groups to assign target WARP client versions to specific devices. This endpoint is in Beta.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`list-deployment-groups.path.account_id`; string, required)

## Query parameters

- `page` (`list-deployment-groups.query.page`; integer, optional) — The page number to return.
  - minimum: `1` · default: `1`
- `per_page` (`list-deployment-groups.query.per_page`; integer, optional) — The maximum number of deployment groups to return per page.
  - maximum: `100` · minimum: `1` · default: `50`

## Code samples

### cf CLI

```cf
cf zero-trust devices deployment-groups list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/deployment-groups \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const deploymentGroups = await client.zeroTrust.devices.deploymentGroups.list({
  account_id: 'account_id',
});

console.log(deploymentGroups);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
deployment_groups = client.zero_trust.devices.deployment_groups.list(
    account_id="account_id",
)
print(deployment_groups)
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
  deploymentGroups, err := client.ZeroTrust.Devices.DeploymentGroups.List(context.TODO(), zero_trust.DeviceDeploymentGroupListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", deploymentGroups)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_device_deployment_groups_list" "example_zero_trust_device_deployment_groups_list" {
  account_id = "account_id"
}
```

## Responses

### 200

Lists deployment group response.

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
  "result": [
    {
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
    }
  ],
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 10,
    "total_count": 10,
    "total_pages": 1
  },
  "success": true
}
```

- `errors` (`list-deployment-groups.response.200.errors`; array of object, required)
  - `code` (`list-deployment-groups.response.200.errors.code`; integer, required)
  - `message` (`list-deployment-groups.response.200.errors.message`; string, required)
- `messages` (`list-deployment-groups.response.200.messages`; array of object, required)
  - `code` (`list-deployment-groups.response.200.messages.code`; integer, required)
  - `message` (`list-deployment-groups.response.200.messages.message`; string, required)
- `result` (`list-deployment-groups.response.200.result`; array of object, required)
  - `created_at` (`list-deployment-groups.response.200.result.created_at`; string, required) — The RFC3339Nano timestamp when the deployment group was created.
    - example: `"2026-02-14T13:17:00.123456789Z"`
  - `id` (`list-deployment-groups.response.200.result.id`; string, required) — The ID of the deployment group.
    - example: `"550e8400-e29b-41d4-a716-446655440000"`
  - `name` (`list-deployment-groups.response.200.result.name`; string, required) — A user-friendly name for the deployment group.
    - maxLength: `255` · minLength: `1` · example: `"Engineering Ring 0"`
  - `updated_at` (`list-deployment-groups.response.200.result.updated_at`; string, required) — The RFC3339Nano timestamp when the deployment group was last updated.
    - example: `"2026-02-14T13:17:00.123456789Z"`
  - `version_config` (`list-deployment-groups.response.200.result.version_config`; array of object, required) — Contains version configurations for different target environments.
    - `target_environment` (`list-deployment-groups.response.200.result.version_config.target_environment`; string, required, nullable) — The target environment for the client version (e.g., windows, macos).
      - example: `"windows"`
    - `version` (`list-deployment-groups.response.200.result.version_config.version`; string, required) — The specific client version to deploy.
      - example: `"2026.6.234.0"`
  - `policy_ids` (`list-deployment-groups.response.200.result.policy_ids`; array of string, optional, nullable) — Contains a list of policy IDs assigned to this deployment group.
    - example: `["policy-uuid-1","policy-uuid-2"]`
- `result_info` (`list-deployment-groups.response.200.result_info`; object, required)
  - example: `{"count":1,"page":1,"per_page":10,"total_count":10,"total_pages":1}`
  - `count` (`list-deployment-groups.response.200.result_info.count`; integer, required) — Number of records in the response.
  - `page` (`list-deployment-groups.response.200.result_info.page`; integer, required) — The page size number of the response.
  - `per_page` (`list-deployment-groups.response.200.result_info.per_page`; integer, required) — The limit for the number of records in the response.
  - `total_count` (`list-deployment-groups.response.200.result_info.total_count`; integer, required) — Total number of records available.
  - `total_pages` (`list-deployment-groups.response.200.result_info.total_pages`; integer, optional) — Total number of pages available.
- `success` (`list-deployment-groups.response.200.success`; boolean, required) — Indicates whether the API call was successful.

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

- `errors` (`list-deployment-groups.response.4XX.errors`; array of object, required)
  - `code` (`list-deployment-groups.response.4XX.errors.code`; integer, required)
  - `message` (`list-deployment-groups.response.4XX.errors.message`; string, required)
- `messages` (`list-deployment-groups.response.4XX.messages`; array of object, required)
  - `code` (`list-deployment-groups.response.4XX.messages.code`; integer, required)
  - `message` (`list-deployment-groups.response.4XX.messages.message`; string, required)
- `result` (`list-deployment-groups.response.4XX.result`; object, required, nullable)
- `success` (`list-deployment-groups.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/deployment-groups/methods/list/index.md
