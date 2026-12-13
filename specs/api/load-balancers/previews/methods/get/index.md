---
title: "Preview Result"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Preview Result

Path: API Reference › Load Balancers › Previews

`GET /accounts/{account_id}/load_balancers/preview/{preview_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/load_balancers/preview/{preview_id}`

Get the result of a previous preview operation using the provided preview_id.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `preview_id` (`account-load-balancer-monitors-preview-result.path.preview_id`; string, required)
  - example: `"p1aba936b94213e5b8dca0c0dbf1f9cc"`
- `account_id` (`account-load-balancer-monitors-preview-result.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf load-balancers previews get <preview-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/load_balancers/preview/$PREVIEW_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const preview = await client.loadBalancers.previews.get('p1aba936b94213e5b8dca0c0dbf1f9cc', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(preview);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
preview = client.load_balancers.previews.get(
    preview_id="p1aba936b94213e5b8dca0c0dbf1f9cc",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(preview)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/load_balancers"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  preview, err := client.LoadBalancers.Previews.Get(
    context.TODO(),
    "p1aba936b94213e5b8dca0c0dbf1f9cc",
    load_balancers.PreviewGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", preview)
}

```

## Responses

### 200

Preview Result response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "abwlnp5jbqn45ecgxd03erbgtxtqai0d": {
      "healthy": true,
      "origins": [
        {
          "originone.example.com.": {
            "failure_reason": "No failures",
            "healthy": true,
            "response_code": 200,
            "rtt": "66ms"
          }
        }
      ]
    }
  }
}
```

- `errors` (`account-load-balancer-monitors-preview-result.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-monitors-preview-result.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-monitors-preview-result.response.200.errors.message`; string, required)
- `messages` (`account-load-balancer-monitors-preview-result.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-monitors-preview-result.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-monitors-preview-result.response.200.messages.message`; string, required)
- `success` (`account-load-balancer-monitors-preview-result.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-load-balancer-monitors-preview-result.response.200.result`; map of object, required) — Resulting health data from a preview operation.
  - example: `{"abwlnp5jbqn45ecgxd03erbgtxtqai0d":{"healthy":true,"origins":[{"originone.example.com.":{"failure_reason":"No failures","healthy":true,"response_code":200,"rtt":"66ms"}}]}}`

### 4XX

Preview Result response failure.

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

- `errors` (`account-load-balancer-monitors-preview-result.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancer-monitors-preview-result.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancer-monitors-preview-result.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancer-monitors-preview-result.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/previews/methods/get/index.md
