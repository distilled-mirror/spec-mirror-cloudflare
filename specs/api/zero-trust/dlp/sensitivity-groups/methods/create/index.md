---
title: "Creates a new sensitivity group."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Creates a new sensitivity group.

Path: API Reference › Zero Trust › DLP › Sensitivity Groups

`POST /accounts/{account_id}/dlp/sensitivity_groups`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/sensitivity_groups`

Creates a sensitivity group, optionally from a template.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-sensitivity-groups-create.path.account_id`; string, required)

## Request body

_Required._

Attributes of the new sensitivity group.

- `name` (`dlp-sensitivity-groups-create.name`; string, required)
- `description` (`dlp-sensitivity-groups-create.description`; string, optional, nullable)
- `levels` (`dlp-sensitivity-groups-create.levels`; array of object, optional) — Levels to create with the group. Mutually exclusive with `template_id`.
  - `name` (`dlp-sensitivity-groups-create.levels.name`; string, required)
  - `description` (`dlp-sensitivity-groups-create.levels.description`; string, optional, nullable)
- `template_id` (`dlp-sensitivity-groups-create.template_id`; string, optional, nullable)
  - format: `uuid`

## Example request

```json
{
  "description": "string",
  "levels": [
    {
      "description": "string",
      "name": "string"
    }
  ],
  "name": "string",
  "template_id": "c6d67e98-83ea-49f0-8812-e4abae2b68bc"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp sensitivity-groups create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/sensitivity_groups \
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

const sensitivityGroup = await client.zeroTrust.dlp.sensitivityGroups.create({
  account_id: 'account_id',
  name: 'name',
});

console.log(sensitivityGroup.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
sensitivity_group = client.zero_trust.dlp.sensitivity_groups.create(
    account_id="account_id",
    name="name",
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
  sensitivityGroup, err := client.ZeroTrust.DLP.SensitivityGroups.New(context.TODO(), zero_trust.DLPSensitivityGroupNewParams{
    AccountID: cloudflare.F("account_id"),
    Name: cloudflare.F("name"),
  })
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

Sensitivity group created successfully.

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

- `errors` (`dlp-sensitivity-groups-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-sensitivity-groups-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-sensitivity-groups-create.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-sensitivity-groups-create.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-sensitivity-groups-create.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-sensitivity-groups-create.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-sensitivity-groups-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-sensitivity-groups-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-sensitivity-groups-create.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-sensitivity-groups-create.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-sensitivity-groups-create.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-sensitivity-groups-create.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-sensitivity-groups-create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-sensitivity-groups-create.response.200.result`; object, optional)
  - `created_at` (`dlp-sensitivity-groups-create.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`dlp-sensitivity-groups-create.response.200.result.id`; string, required)
    - format: `uuid`
  - `levels` (`dlp-sensitivity-groups-create.response.200.result.levels`; array of object, required)
    - `created_at` (`dlp-sensitivity-groups-create.response.200.result.levels.created_at`; string, required)
      - format: `date-time`
    - `id` (`dlp-sensitivity-groups-create.response.200.result.levels.id`; string, required)
      - format: `uuid`
    - `name` (`dlp-sensitivity-groups-create.response.200.result.levels.name`; string, required)
    - `updated_at` (`dlp-sensitivity-groups-create.response.200.result.levels.updated_at`; string, required)
      - format: `date-time`
    - `description` (`dlp-sensitivity-groups-create.response.200.result.levels.description`; string, optional, nullable)
  - `name` (`dlp-sensitivity-groups-create.response.200.result.name`; string, required)
  - `updated_at` (`dlp-sensitivity-groups-create.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`dlp-sensitivity-groups-create.response.200.result.description`; string, optional, nullable)
  - `template_id` (`dlp-sensitivity-groups-create.response.200.result.template_id`; string, optional, nullable)
    - format: `uuid`

### 4XX

Sensitivity group creation failed.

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

- `errors` (`dlp-sensitivity-groups-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-sensitivity-groups-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-sensitivity-groups-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-sensitivity-groups-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/sensitivity-groups/methods/create/index.md
