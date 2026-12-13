---
title: "Update the attributes of a single sensitivity group."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update the attributes of a single sensitivity group.

Path: API Reference › Zero Trust › DLP › Sensitivity Groups

`PUT /accounts/{account_id}/dlp/sensitivity_groups/{sensitivity_group_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/sensitivity_groups/{sensitivity_group_id}`

Updates a sensitivity group and its levels.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-sensitivity-groups-update.path.account_id`; string, required)
- `sensitivity_group_id` (`dlp-sensitivity-groups-update.path.sensitivity_group_id`; string, required)
  - format: `uuid`

## Request body

_Required._

Attributes of the sensitivity group to update.

- `description` (`dlp-sensitivity-groups-update.description`; string, optional, nullable)
- `levels` (`dlp-sensitivity-groups-update.levels`; array of unknown, optional, nullable) — The desired final state of levels. - `None` (omitted): no level changes. - `Some([])`: delete all levels. - `Some([...])`: desired final set + order.
  - `description` (`dlp-sensitivity-groups-update.levels.description`; string, optional, nullable)
  - `name` (`dlp-sensitivity-groups-update.levels.name`; string, optional, nullable)
  - `id` (`dlp-sensitivity-groups-update.levels.id`; string, optional, nullable) — If `None` (omitted), a new level will be created. Otherwise, an existing level will be updated.
    - format: `uuid`
- `name` (`dlp-sensitivity-groups-update.name`; string, optional, nullable)

## Example request

```json
{
  "description": "string",
  "levels": [
    {
      "description": "string",
      "name": "string",
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    }
  ],
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp sensitivity-groups update <sensitivity-group-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/sensitivity_groups/$SENSITIVITY_GROUP_ID \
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

const sensitivityGroup = await client.zeroTrust.dlp.sensitivityGroups.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(sensitivityGroup.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
sensitivity_group = client.zero_trust.dlp.sensitivity_groups.update(
    sensitivity_group_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(sensitivity_group.id)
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
  sensitivityGroup, err := client.ZeroTrust.DLP.SensitivityGroups.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPSensitivityGroupUpdateParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", sensitivityGroup.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_sensitivity_group" "example_zero_trust_dlp_sensitivity_group" {
  account_id = "account_id"
  name = "name"
  description = "description"
}

# Import an existing cloudflare_zero_trust_dlp_sensitivity_group:
# terraform import cloudflare_zero_trust_dlp_sensitivity_group.example '<account_id>/<sensitivity_group_id>'
```

## Responses

### 200

Sensitivity group update was successful.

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
    "levels": [
      {
        "created_at": "2019-08-24T14:15:22Z",
        "description": "string",
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "name": "string",
        "updated_at": "2019-08-24T14:15:22Z"
      }
    ],
    "name": "string",
    "template_id": "c6d67e98-83ea-49f0-8812-e4abae2b68bc",
    "updated_at": "2019-08-24T14:15:22Z"
  }
}
```

- `errors` (`dlp-sensitivity-groups-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-sensitivity-groups-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-sensitivity-groups-update.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-sensitivity-groups-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-sensitivity-groups-update.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-sensitivity-groups-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-sensitivity-groups-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-sensitivity-groups-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-sensitivity-groups-update.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-sensitivity-groups-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-sensitivity-groups-update.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-sensitivity-groups-update.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-sensitivity-groups-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-sensitivity-groups-update.response.200.result`; object, optional)
  - `created_at` (`dlp-sensitivity-groups-update.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`dlp-sensitivity-groups-update.response.200.result.id`; string, required)
    - format: `uuid`
  - `levels` (`dlp-sensitivity-groups-update.response.200.result.levels`; array of object, required)
    - `created_at` (`dlp-sensitivity-groups-update.response.200.result.levels.created_at`; string, required)
      - format: `date-time`
    - `id` (`dlp-sensitivity-groups-update.response.200.result.levels.id`; string, required)
      - format: `uuid`
    - `name` (`dlp-sensitivity-groups-update.response.200.result.levels.name`; string, required)
    - `updated_at` (`dlp-sensitivity-groups-update.response.200.result.levels.updated_at`; string, required)
      - format: `date-time`
    - `description` (`dlp-sensitivity-groups-update.response.200.result.levels.description`; string, optional, nullable)
  - `name` (`dlp-sensitivity-groups-update.response.200.result.name`; string, required)
  - `updated_at` (`dlp-sensitivity-groups-update.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`dlp-sensitivity-groups-update.response.200.result.description`; string, optional, nullable)
  - `template_id` (`dlp-sensitivity-groups-update.response.200.result.template_id`; string, optional, nullable)
    - format: `uuid`

### 4XX

Sensitivity group update failed.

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

- `errors` (`dlp-sensitivity-groups-update.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-sensitivity-groups-update.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-sensitivity-groups-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-sensitivity-groups-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/sensitivity-groups/methods/update/index.md
