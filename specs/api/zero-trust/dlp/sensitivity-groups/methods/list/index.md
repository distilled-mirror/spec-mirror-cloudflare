---
title: "Retrieve all sensitivity groups in an account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieve all sensitivity groups in an account

Path: API Reference › Zero Trust › DLP › Sensitivity Groups

`GET /accounts/{account_id}/dlp/sensitivity_groups`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/sensitivity_groups`

Lists sensitivity groups configured for the account.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-sensitivity-groups-list.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf zero-trust dlp sensitivity-groups list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/sensitivity_groups \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const sensitivityGroupListResponse of client.zeroTrust.dlp.sensitivityGroups.list({
  account_id: 'account_id',
})) {
  console.log(sensitivityGroupListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.dlp.sensitivity_groups.list(
    account_id="account_id",
)
page = page.result[0]
print(page.id)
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
  page, err := client.ZeroTrust.DLP.SensitivityGroups.List(context.TODO(), zero_trust.DLPSensitivityGroupListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_dlp_sensitivity_groups" "example_zero_trust_dlp_sensitivity_groups" {
  account_id = "account_id"
}
```

## Responses

### 200

Sensitivity group read was successful.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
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
  ]
}
```

- `errors` (`dlp-sensitivity-groups-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-sensitivity-groups-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-sensitivity-groups-list.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-sensitivity-groups-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-sensitivity-groups-list.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-sensitivity-groups-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-sensitivity-groups-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-sensitivity-groups-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-sensitivity-groups-list.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-sensitivity-groups-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-sensitivity-groups-list.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-sensitivity-groups-list.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-sensitivity-groups-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-sensitivity-groups-list.response.200.result`; array of object, optional)
  - `created_at` (`dlp-sensitivity-groups-list.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`dlp-sensitivity-groups-list.response.200.result.id`; string, required)
    - format: `uuid`
  - `levels` (`dlp-sensitivity-groups-list.response.200.result.levels`; array of object, required)
    - `created_at` (`dlp-sensitivity-groups-list.response.200.result.levels.created_at`; string, required)
      - format: `date-time`
    - `id` (`dlp-sensitivity-groups-list.response.200.result.levels.id`; string, required)
      - format: `uuid`
    - `name` (`dlp-sensitivity-groups-list.response.200.result.levels.name`; string, required)
    - `updated_at` (`dlp-sensitivity-groups-list.response.200.result.levels.updated_at`; string, required)
      - format: `date-time`
    - `description` (`dlp-sensitivity-groups-list.response.200.result.levels.description`; string, optional, nullable)
  - `name` (`dlp-sensitivity-groups-list.response.200.result.name`; string, required)
  - `updated_at` (`dlp-sensitivity-groups-list.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`dlp-sensitivity-groups-list.response.200.result.description`; string, optional, nullable)
  - `template_id` (`dlp-sensitivity-groups-list.response.200.result.template_id`; string, optional, nullable)
    - format: `uuid`

### 4XX

Sensitivity group read failed.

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

- `errors` (`dlp-sensitivity-groups-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-sensitivity-groups-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-sensitivity-groups-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-sensitivity-groups-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/sensitivity-groups/methods/list/index.md
