---
title: "Update the attributes of a single data class"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update the attributes of a single data class

Path: API Reference › Zero Trust › DLP › Data Classes

`PUT /accounts/{account_id}/dlp/data_classes/{data_class_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/data_classes/{data_class_id}`

Updates the configuration for a data class.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-data-classes-update.path.account_id`; string, required)
- `data_class_id` (`dlp-data-classes-update.path.data_class_id`; string, required)
  - format: `uuid`

## Request body

_Required._

Attributes of the data class to update.

- `data_tags` (`dlp-data-classes-update.data_tags`; array of string, optional, nullable)
  - format: `uuid`
- `description` (`dlp-data-classes-update.description`; string, optional, nullable)
- `expression` (`dlp-data-classes-update.expression`; string, optional, nullable)
- `name` (`dlp-data-classes-update.name`; string, optional, nullable)
- `sensitivity_levels` (`dlp-data-classes-update.sensitivity_levels`; array of object, optional, nullable)
  - `group_id` (`dlp-data-classes-update.sensitivity_levels.group_id`; string, required)
    - format: `uuid`
  - `level_id` (`dlp-data-classes-update.sensitivity_levels.level_id`; string, required)
    - format: `uuid`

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
cf zero-trust dlp data-classes update <data-class-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/data_classes/$DATA_CLASS_ID \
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

const dataClass = await client.zeroTrust.dlp.dataClasses.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(dataClass.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
data_class = client.zero_trust.dlp.data_classes.update(
    data_class_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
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
  dataClass, err := client.ZeroTrust.DLP.DataClasses.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPDataClassUpdateParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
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

Data class update was successful.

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

- `errors` (`dlp-data-classes-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-data-classes-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-data-classes-update.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-data-classes-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-data-classes-update.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-data-classes-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-data-classes-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-data-classes-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-data-classes-update.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-data-classes-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-data-classes-update.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-data-classes-update.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-data-classes-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-data-classes-update.response.200.result`; object, optional)
  - `created_at` (`dlp-data-classes-update.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `data_tags` (`dlp-data-classes-update.response.200.result.data_tags`; array of string, required)
    - format: `uuid`
  - `expression` (`dlp-data-classes-update.response.200.result.expression`; string, required)
  - `id` (`dlp-data-classes-update.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-data-classes-update.response.200.result.name`; string, required)
  - `sensitivity_levels` (`dlp-data-classes-update.response.200.result.sensitivity_levels`; array of object, required)
    - `group_id` (`dlp-data-classes-update.response.200.result.sensitivity_levels.group_id`; string, required)
      - format: `uuid`
    - `level_id` (`dlp-data-classes-update.response.200.result.sensitivity_levels.level_id`; string, required)
      - format: `uuid`
  - `updated_at` (`dlp-data-classes-update.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`dlp-data-classes-update.response.200.result.description`; string, optional, nullable)

### 4XX

Data class update failed.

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

- `errors` (`dlp-data-classes-update.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-data-classes-update.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-data-classes-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-data-classes-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/data-classes/methods/update/index.md
