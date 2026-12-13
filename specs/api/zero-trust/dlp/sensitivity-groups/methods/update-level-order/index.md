---
title: "Set the ordering of levels within a sensitivity group."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set the ordering of levels within a sensitivity group.

Path: API Reference › Zero Trust › DLP › Sensitivity Groups

`PUT /accounts/{account_id}/dlp/sensitivity_groups/{sensitivity_group_id}/level_order`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/sensitivity_groups/{sensitivity_group_id}/level_order`

Updates the order of sensitivity levels in a group.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-sensitivity-groups-put-level-order.path.account_id`; string, required)
- `sensitivity_group_id` (`dlp-sensitivity-groups-put-level-order.path.sensitivity_group_id`; string, required)
  - format: `uuid`

## Request body

_Required._

Desired ordered list of level IDs.

- `level_ids` (`dlp-sensitivity-groups-put-level-order.level_ids`; array of string, required)
  - format: `uuid`

## Example request

```json
{
  "level_ids": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp sensitivity-groups update-level-order <sensitivity-group-id> \
    --level-ids <level-ids>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/sensitivity_groups/$SENSITIVITY_GROUP_ID/level_order \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"level_ids":["<value>"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const order = await client.zeroTrust.dlp.sensitivityGroups.levels.order.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id', level_ids: ['182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e'] },
);

console.log(order.level_ids);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
order = client.zero_trust.dlp.sensitivity_groups.levels.order.update(
    sensitivity_group_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    level_ids=["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"],
)
print(order.level_ids)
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
  order, err := client.ZeroTrust.DLP.SensitivityGroups.Levels.Order.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPSensitivityGroupLevelOrderUpdateParams{
      AccountID: cloudflare.F("account_id"),
      LevelIDs: cloudflare.F([]string{"182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", order.LevelIDs)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_sensitivity_level_order" "example_zero_trust_dlp_sensitivity_level_order" {
  account_id = "account_id"
  sensitivity_group_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  level_ids = ["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"]
}

# Import an existing cloudflare_zero_trust_dlp_sensitivity_level_order:
# terraform import cloudflare_zero_trust_dlp_sensitivity_level_order.example '<account_id>/<sensitivity_group_id>'
```

## Responses

### 200

Level order update was successful.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "level_ids": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ]
  }
}
```

- `errors` (`dlp-sensitivity-groups-put-level-order.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-sensitivity-groups-put-level-order.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-sensitivity-groups-put-level-order.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-sensitivity-groups-put-level-order.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-sensitivity-groups-put-level-order.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-sensitivity-groups-put-level-order.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-sensitivity-groups-put-level-order.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-sensitivity-groups-put-level-order.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-sensitivity-groups-put-level-order.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-sensitivity-groups-put-level-order.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-sensitivity-groups-put-level-order.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-sensitivity-groups-put-level-order.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-sensitivity-groups-put-level-order.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-sensitivity-groups-put-level-order.response.200.result`; object, optional) — The ordered list of level IDs for a sensitivity group. Used to get and set the ordering of levels independently of level attributes.
  - `level_ids` (`dlp-sensitivity-groups-put-level-order.response.200.result.level_ids`; array of string, required)
    - format: `uuid`

### 4XX

Level order update failed.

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

- `errors` (`dlp-sensitivity-groups-put-level-order.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-sensitivity-groups-put-level-order.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-sensitivity-groups-put-level-order.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-sensitivity-groups-put-level-order.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/sensitivity-groups/methods/update-level-order/index.md
