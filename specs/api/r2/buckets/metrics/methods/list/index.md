---
title: "Get Account-Level Metrics"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Account-Level Metrics

Path: API Reference › R2 › Buckets › Metrics

`GET /accounts/{account_id}/r2/metrics`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/metrics`

Get Storage/Object Count Metrics across all buckets in your account. Note that Account-Level Metrics may not immediately reflect the latest data.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-get-account-level-metrics.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf r2 buckets metrics list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/metrics \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const metrics = await client.r2.buckets.metrics.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(metrics.infrequentAccess);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
metrics = client.r2.buckets.metrics.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(metrics.infrequent_access)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/r2"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  metrics, err := client.R2.Buckets.Metrics.List(context.TODO(), r2.BucketMetricListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", metrics.InfrequentAccess)
}

```

## Responses

### 200

Get Account-Level Metrics response.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {
    "infrequentAccess": {
      "published": {
        "metadataSize": 0,
        "objects": 0,
        "payloadSize": 0
      },
      "uploaded": {
        "metadataSize": 0,
        "objects": 0,
        "payloadSize": 0
      }
    },
    "standard": {
      "published": {
        "metadataSize": 0,
        "objects": 0,
        "payloadSize": 0
      },
      "uploaded": {
        "metadataSize": 0,
        "objects": 0,
        "payloadSize": 0
      }
    }
  },
  "success": true
}
```

- `errors` (`r2-get-account-level-metrics.response.200.errors`; array of object, required)
  - `code` (`r2-get-account-level-metrics.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-account-level-metrics.response.200.errors.message`; string, required)
- `messages` (`r2-get-account-level-metrics.response.200.messages`; array of string, required)
- `result` (`r2-get-account-level-metrics.response.200.result`; object, required) — Metrics based on the class they belong to.
  - `infrequentAccess` (`r2-get-account-level-metrics.response.200.result.infrequentAccess`; object, optional) — Metrics based on what state they are in(uploaded or published).
    - `published` (`r2-get-account-level-metrics.response.200.result.infrequentAccess.published`; object, optional) — Metrics on number of objects/amount of storage used.
      - `metadataSize` (`r2-get-account-level-metrics.response.200.result.infrequentAccess.published.metadataSize`; number, optional) — Amount of.
      - `objects` (`r2-get-account-level-metrics.response.200.result.infrequentAccess.published.objects`; number, optional) — Number of objects stored.
      - `payloadSize` (`r2-get-account-level-metrics.response.200.result.infrequentAccess.published.payloadSize`; number, optional) — Amount of storage used by object data.
    - `uploaded` (`r2-get-account-level-metrics.response.200.result.infrequentAccess.uploaded`; object, optional) — Metrics on number of objects/amount of storage used.
      - `metadataSize` (`r2-get-account-level-metrics.response.200.result.infrequentAccess.uploaded.metadataSize`; number, optional) — Amount of.
      - `objects` (`r2-get-account-level-metrics.response.200.result.infrequentAccess.uploaded.objects`; number, optional) — Number of objects stored.
      - `payloadSize` (`r2-get-account-level-metrics.response.200.result.infrequentAccess.uploaded.payloadSize`; number, optional) — Amount of storage used by object data.
  - `standard` (`r2-get-account-level-metrics.response.200.result.standard`; object, optional) — Metrics based on what state they are in(uploaded or published).
    - `published` (`r2-get-account-level-metrics.response.200.result.standard.published`; object, optional) — Metrics on number of objects/amount of storage used.
      - `metadataSize` (`r2-get-account-level-metrics.response.200.result.standard.published.metadataSize`; number, optional) — Amount of.
      - `objects` (`r2-get-account-level-metrics.response.200.result.standard.published.objects`; number, optional) — Number of objects stored.
      - `payloadSize` (`r2-get-account-level-metrics.response.200.result.standard.published.payloadSize`; number, optional) — Amount of storage used by object data.
    - `uploaded` (`r2-get-account-level-metrics.response.200.result.standard.uploaded`; object, optional) — Metrics on number of objects/amount of storage used.
      - `metadataSize` (`r2-get-account-level-metrics.response.200.result.standard.uploaded.metadataSize`; number, optional) — Amount of.
      - `objects` (`r2-get-account-level-metrics.response.200.result.standard.uploaded.objects`; number, optional) — Number of objects stored.
      - `payloadSize` (`r2-get-account-level-metrics.response.200.result.standard.uploaded.payloadSize`; number, optional) — Amount of storage used by object data.
- `success` (`r2-get-account-level-metrics.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Get Account-Level Metrics response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`r2-get-account-level-metrics.response.4XX.errors`; array of object, required)
  - `code` (`r2-get-account-level-metrics.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-account-level-metrics.response.4XX.errors.message`; string, required)
- `messages` (`r2-get-account-level-metrics.response.4XX.messages`; array of string, required)
- `result` (`r2-get-account-level-metrics.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-get-account-level-metrics.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/metrics/methods/list/index.md
