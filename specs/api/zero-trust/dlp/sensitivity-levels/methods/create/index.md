---
title: "Creates a new sensitivity level."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Creates a new sensitivity level.

Path: API Reference › Zero Trust › DLP › Sensitivity Levels

`POST /accounts/{account_id}/dlp/sensitivity_groups/{sensitivity_group_id}/levels`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/sensitivity_groups/{sensitivity_group_id}/levels`

Creates a sensitivity level in a group.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-sensitivity-levels-create.path.account_id`; string, required)
- `sensitivity_group_id` (`dlp-sensitivity-levels-create.path.sensitivity_group_id`; string, required)
  - format: `uuid`

## Request body

_Required._

Attributes of the new sensitivity level.

- `name` (`dlp-sensitivity-levels-create.name`; string, required)
- `description` (`dlp-sensitivity-levels-create.description`; string, optional, nullable)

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
cf zero-trust dlp sensitivity-levels create <sensitivity-group-id> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/sensitivity_groups/$SENSITIVITY_GROUP_ID/levels \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const level = await client.zeroTrust.dlp.sensitivityGroups.levels.create(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id', name: 'name' },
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
level = client.zero_trust.dlp.sensitivity_groups.levels.create(
    sensitivity_group_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    name="name",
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
  level, err := client.ZeroTrust.DLP.SensitivityGroups.Levels.New(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPSensitivityGroupLevelNewParams{
      AccountID: cloudflare.F("account_id"),
      Name: cloudflare.F("name"),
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

Sensitivity level created successfully.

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

- `errors` (`dlp-sensitivity-levels-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-sensitivity-levels-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-sensitivity-levels-create.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-sensitivity-levels-create.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-sensitivity-levels-create.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-sensitivity-levels-create.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-sensitivity-levels-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-sensitivity-levels-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-sensitivity-levels-create.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-sensitivity-levels-create.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-sensitivity-levels-create.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-sensitivity-levels-create.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-sensitivity-levels-create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-sensitivity-levels-create.response.200.result`; object, optional)
  - `created_at` (`dlp-sensitivity-levels-create.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`dlp-sensitivity-levels-create.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-sensitivity-levels-create.response.200.result.name`; string, required)
  - `updated_at` (`dlp-sensitivity-levels-create.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`dlp-sensitivity-levels-create.response.200.result.description`; string, optional, nullable)

### 4XX

Sensitivity level creation failed.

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

- `errors` (`dlp-sensitivity-levels-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-sensitivity-levels-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-sensitivity-levels-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-sensitivity-levels-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/sensitivity-levels/methods/create/index.md
