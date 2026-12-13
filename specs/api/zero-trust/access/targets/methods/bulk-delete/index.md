---
title: "Delete targets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete targets

Path: API Reference › Zero Trust › Access › Targets

`POST /accounts/{account_id}/infrastructure/targets/batch_delete`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/infrastructure/targets/batch_delete`

Removes one or more targets.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`infra-targets-delete-batch-post.path.account_id`; string, required) — Account identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `target_ids` (`infra-targets-delete-batch-post.target_ids`; array of string, required) — List of target IDs to bulk delete
  - format: `uuid` · maxLength: `36`

## Example request

```json
{
  "target_ids": [
    "0191dce4-9ab4-7fce-b660-8e5dec5172da"
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust access targets bulk-delete \
    --target-ids <target-ids>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/infrastructure/targets/batch_delete \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"target_ids":["0191dce4-9ab4-7fce-b660-8e5dec5172da"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.zeroTrust.access.infrastructure.targets.bulkDeleteV2({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  target_ids: ['182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e'],
});
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.zero_trust.access.infrastructure.targets.bulk_delete_v2(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    target_ids=["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"],
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.ZeroTrust.Access.Infrastructure.Targets.BulkDeleteV2(context.TODO(), zero_trust.AccessInfrastructureTargetBulkDeleteV2Params{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    TargetIDs: cloudflare.F([]string{"182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"}),
  })
  if err != nil {
    panic(err.Error())
  }
}

```

## Responses

### 200

Successfully deleted the targets.

### 4XX

Failed to delete the targets.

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

- `errors` (`infra-targets-delete-batch-post.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`infra-targets-delete-batch-post.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`infra-targets-delete-batch-post.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`infra-targets-delete-batch-post.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/targets/methods/bulk-delete/index.md
