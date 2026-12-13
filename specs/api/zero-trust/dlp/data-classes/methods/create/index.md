---
title: "Creates a new data class"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Creates a new data class

Path: API Reference › Zero Trust › DLP › Data Classes

`POST /accounts/{account_id}/dlp/data_classes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/data_classes`

Creates a data class for use in DLP profiles.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-data-classes-create.path.account_id`; string, required)

## Request body

_Required._

Attributes of the new data class.

- `data_tags` (`dlp-data-classes-create.data_tags`; array of string, required)
  - format: `uuid`
- `expression` (`dlp-data-classes-create.expression`; string, required)
- `name` (`dlp-data-classes-create.name`; string, required)
- `sensitivity_levels` (`dlp-data-classes-create.sensitivity_levels`; array of object, required)
  - `group_id` (`dlp-data-classes-create.sensitivity_levels.group_id`; string, required)
    - format: `uuid`
  - `level_id` (`dlp-data-classes-create.sensitivity_levels.level_id`; string, required)
    - format: `uuid`
- `description` (`dlp-data-classes-create.description`; string, optional, nullable)

## Example request

```json
{
  "data_tags": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "description": "string",
  "expression": "string",
  "name": "string",
  "sensitivity_levels": [
    {
      "group_id": "306db4e0-7449-4501-b76f-075576fe2d8f",
      "level_id": "3cb85fcc-c00c-4c83-ae89-cd2568531125"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp data-classes create \
    --data-tags <data-tags> \
    --expression <expression> \
    --name <name> \
    --sensitivity-levels <sensitivity-levels>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/data_classes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"data_tags":["<value>"],"expression":"<expression>","name":"<name>","sensitivity_levels":[{"group_id":"<group_id>","level_id":"<level_id>"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dataClass = await client.zeroTrust.dlp.dataClasses.create({
  account_id: 'account_id',
  data_tags: ['182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e'],
  expression: 'expression',
  name: 'name',
  sensitivity_levels: [
    {
      group_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
      level_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
    },
  ],
});

console.log(dataClass.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
data_class = client.zero_trust.dlp.data_classes.create(
    account_id="account_id",
    data_tags=["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"],
    expression="expression",
    name="name",
    sensitivity_levels=[{
        "group_id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
        "level_id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    }],
)
print(data_class.id)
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
  dataClass, err := client.ZeroTrust.DLP.DataClasses.New(context.TODO(), zero_trust.DLPDataClassNewParams{
    AccountID: cloudflare.F("account_id"),
    DataTags: cloudflare.F([]string{"182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"}),
    Expression: cloudflare.F("expression"),
    Name: cloudflare.F("name"),
    SensitivityLevels: cloudflare.F([]zero_trust.DLPDataClassNewParamsSensitivityLevel{zero_trust.DLPDataClassNewParamsSensitivityLevel{
      GroupID: cloudflare.F("182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"),
      LevelID: cloudflare.F("182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dataClass.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_data_class" "example_zero_trust_dlp_data_class" {
  account_id = "account_id"
  data_tags = ["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"]
  expression = "expression"
  name = "name"
  sensitivity_levels = [{
    group_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
    level_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  }]
  description = "description"
}

# Import an existing cloudflare_zero_trust_dlp_data_class:
# terraform import cloudflare_zero_trust_dlp_data_class.example '<account_id>/<data_class_id>'
```

## Responses

### 200

Data class created successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "data_tags": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "description": "string",
    "expression": "string",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "sensitivity_levels": [
      {
        "group_id": "306db4e0-7449-4501-b76f-075576fe2d8f",
        "level_id": "3cb85fcc-c00c-4c83-ae89-cd2568531125"
      }
    ],
    "updated_at": "2019-08-24T14:15:22Z"
  }
}
```

- `errors` (`dlp-data-classes-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-data-classes-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-data-classes-create.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-data-classes-create.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-data-classes-create.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-data-classes-create.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-data-classes-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-data-classes-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-data-classes-create.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-data-classes-create.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-data-classes-create.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-data-classes-create.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-data-classes-create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-data-classes-create.response.200.result`; object, optional)
  - `created_at` (`dlp-data-classes-create.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `data_tags` (`dlp-data-classes-create.response.200.result.data_tags`; array of string, required)
    - format: `uuid`
  - `expression` (`dlp-data-classes-create.response.200.result.expression`; string, required)
  - `id` (`dlp-data-classes-create.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-data-classes-create.response.200.result.name`; string, required)
  - `sensitivity_levels` (`dlp-data-classes-create.response.200.result.sensitivity_levels`; array of object, required)
    - `group_id` (`dlp-data-classes-create.response.200.result.sensitivity_levels.group_id`; string, required)
      - format: `uuid`
    - `level_id` (`dlp-data-classes-create.response.200.result.sensitivity_levels.level_id`; string, required)
      - format: `uuid`
  - `updated_at` (`dlp-data-classes-create.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`dlp-data-classes-create.response.200.result.description`; string, optional, nullable)

### 4XX

Data class creation failed.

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

- `errors` (`dlp-data-classes-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-data-classes-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-data-classes-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-data-classes-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/data-classes/methods/create/index.md
