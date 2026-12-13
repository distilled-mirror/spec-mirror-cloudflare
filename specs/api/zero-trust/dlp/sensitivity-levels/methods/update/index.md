---
title: "Update the attributes of a single sensitivity level."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update the attributes of a single sensitivity level.

Path: API Reference › Zero Trust › DLP › Sensitivity Levels

`PUT /accounts/{account_id}/dlp/sensitivity_groups/{sensitivity_group_id}/levels/{sensitivity_level_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/sensitivity_groups/{sensitivity_group_id}/levels/{sensitivity_level_id}`

Updates a sensitivity level in a group.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-sensitivity-levels-update.path.account_id`; string, required)
- `sensitivity_group_id` (`dlp-sensitivity-levels-update.path.sensitivity_group_id`; string, required)
  - format: `uuid`
- `sensitivity_level_id` (`dlp-sensitivity-levels-update.path.sensitivity_level_id`; string, required)
  - format: `uuid`

## Request body

_Required._

Attributes of the sensitivity level to update.

- `description` (`dlp-sensitivity-levels-update.description`; string, optional, nullable)
- `name` (`dlp-sensitivity-levels-update.name`; string, optional, nullable)

## Example request

```json
{
  "description": "string",
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp sensitivity-levels update <sensitivity-level-id> \
    --sensitivity-group-id <sensitivity-group-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/sensitivity_groups/$SENSITIVITY_GROUP_ID/levels/$SENSITIVITY_LEVEL_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const level = await client.zeroTrust.dlp.sensitivityGroups.levels.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id', sensitivity_group_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e' },
);

console.log(level.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
level = client.zero_trust.dlp.sensitivity_groups.levels.update(
    sensitivity_level_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    sensitivity_group_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
)
print(level.id)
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
  level, err := client.ZeroTrust.DLP.SensitivityGroups.Levels.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPSensitivityGroupLevelUpdateParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", level.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_sensitivity_level" "example_zero_trust_dlp_sensitivity_level" {
  account_id = "account_id"
  sensitivity_group_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  name = "name"
  description = "description"
}

# Import an existing cloudflare_zero_trust_dlp_sensitivity_level:
# terraform import cloudflare_zero_trust_dlp_sensitivity_level.example '<account_id>/<sensitivity_group_id>/<sensitivity_level_id>'
```

## Responses

### 200

Sensitivity level update was successful.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "description": "string",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "updated_at": "2019-08-24T14:15:22Z"
  }
}
```

- `errors` (`dlp-sensitivity-levels-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-sensitivity-levels-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-sensitivity-levels-update.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-sensitivity-levels-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-sensitivity-levels-update.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-sensitivity-levels-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-sensitivity-levels-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-sensitivity-levels-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-sensitivity-levels-update.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-sensitivity-levels-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-sensitivity-levels-update.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-sensitivity-levels-update.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-sensitivity-levels-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-sensitivity-levels-update.response.200.result`; object, optional)
  - `created_at` (`dlp-sensitivity-levels-update.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`dlp-sensitivity-levels-update.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-sensitivity-levels-update.response.200.result.name`; string, required)
  - `updated_at` (`dlp-sensitivity-levels-update.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`dlp-sensitivity-levels-update.response.200.result.description`; string, optional, nullable)

### 4XX

Sensitivity level update failed.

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

- `errors` (`dlp-sensitivity-levels-update.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-sensitivity-levels-update.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-sensitivity-levels-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-sensitivity-levels-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/sensitivity-levels/methods/update/index.md
