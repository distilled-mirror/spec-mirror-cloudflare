---
title: "Images usage statistics"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Images usage statistics

Path: API Reference › Images

`GET /accounts/{account_id}/images/v1/stats`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v1/stats`

Fetch image statistics details for Cloudflare Images. The returned statistics detail storage usage, including the current image count vs this account's allowance.

Accepted token permissions (at least one required): `Images Metadata Read`, `Images Read`, `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-images-usage-statistics.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf images stats
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v1/stats \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const stat = await client.images.v1.stats.get({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(stat.count);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
stat = client.images.v1.stats.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(stat.count)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/images"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  stat, err := client.Images.V1.Stats.Get(context.TODO(), images.V1StatGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", stat.Count)
}

```

## Responses

### 200

Images usage statistics response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "count": {
      "allowed": 100000,
      "current": 1000
    }
  },
  "success": true
}
```

- `errors` (`cloudflare-images-images-usage-statistics.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-images-usage-statistics.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-images-usage-statistics.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-images-usage-statistics.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-images-usage-statistics.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-images-usage-statistics.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-images-usage-statistics.response.200.result`; object, required)
  - `count` (`cloudflare-images-images-usage-statistics.response.200.result.count`; object, optional)
    - `allowed` (`cloudflare-images-images-usage-statistics.response.200.result.count.allowed`; number, optional) — Cloudflare Images allowed usage.
      - example: `100000`
    - `current` (`cloudflare-images-images-usage-statistics.response.200.result.count.current`; number, optional) — Cloudflare Images current usage.
      - example: `1000`
- `success` (`cloudflare-images-images-usage-statistics.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Images usage statistics response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "count": {
      "allowed": 100000,
      "current": 1000
    }
  },
  "success": true
}
```

Any of the following:

- `images_images_stats_response`
  - `errors` (`images_images_stats_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_images_stats_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_images_stats_response.errors.message`; string, required)
  - `messages` (`images_images_stats_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_images_stats_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_images_stats_response.messages.message`; string, required)
  - `result` (`images_images_stats_response.result`; object, required)
    - `count` (`images_images_stats_response.result.count`; object, optional)
      - `allowed` (`images_images_stats_response.result.count.allowed`; number, optional) — Cloudflare Images allowed usage.
        - example: `100000`
      - `current` (`images_images_stats_response.result.count.current`; number, optional) — Cloudflare Images current usage.
        - example: `1000`
  - `success` (`images_images_stats_response.success`; boolean, required) — Whether the API call was successful
    - one of `true` · example: `true`
- `images_api-response-common-failure`
  - `errors` (`images_api-response-common-failure.errors`; array of object, required)
    - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `messages` (`images_api-response-common-failure.messages`; array of object, required)
    - example: `[]`
  - `result` (`images_api-response-common-failure.result`; object, required, nullable)
    - one of `null`
  - `success` (`images_api-response-common-failure.success`; boolean, required) — Whether the API call was successful
    - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/images/methods/stats/index.md
