---
title: "SSL/TLS Recommendation"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# SSL/TLS Recommendation

> **Deprecated.**

Path: API Reference › SSL › Recommendations

`GET /zones/{zone_id}/ssl/recommendation`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/ssl/recommendation`

Retrieve the SSL/TLS Recommender's recommendation for a zone.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.path.zone_id`; string, required)
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf ssl recommendations get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/ssl/recommendation \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const recommendation = await client.ssl.recommendations.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(recommendation.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
recommendation = client.ssl.recommendations.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(recommendation.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/ssl"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  recommendation, err := client.SSL.Recommendations.Get(context.TODO(), ssl.RecommendationGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", recommendation.ID)
}

```

## Responses

### 200

SSL/TLS Recommendation response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "editable": true,
    "id": "ssl_automatic_mode",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "next_scheduled_scan": "2014-01-01T05:20:00.12345Z",
    "value": "auto"
  },
  "success": true
}
```

- `errors` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.200.errors.message`; string, required)
- `messages` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.200.messages.message`; string, required)
- `result` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.200.result`; object, required)
  - `editable` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.200.result.editable`; boolean, required) — Whether this setting can be updated or not.
  - `id` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.200.result.id`; string, required)
    - example: `"ssl_automatic_mode"`
  - `modified_on` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.200.result.modified_on`; string, required) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `value` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.200.result.value`; string, required) — Current setting of the automatic SSL/TLS.
    - one of `"auto"`, `"custom"` · example: `"auto"`
  - `next_scheduled_scan` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.200.result.next_scheduled_scan`; string, optional, nullable) — Next time this zone will be scanned by the Automatic SSL/TLS.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `success` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.200.success`; boolean, required) — Indicates the API call's success or failure.
  - example: `true`

### 4XX

SSL/TLS Recommendation response failure.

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
  "result": {
    "editable": true,
    "id": "ssl_automatic_mode",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "next_scheduled_scan": "2014-01-01T05:20:00.12345Z",
    "value": "auto"
  },
  "success": false
}
```

- `errors` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.4XX.result`; object, required)
  - `editable` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.4XX.result.editable`; boolean, required) — Whether this setting can be updated or not.
  - `id` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.4XX.result.id`; string, required)
    - example: `"ssl_automatic_mode"`
  - `modified_on` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.4XX.result.modified_on`; string, required) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `value` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.4XX.result.value`; string, required) — Current setting of the automatic SSL/TLS.
    - one of `"auto"`, `"custom"` · example: `"auto"`
  - `next_scheduled_scan` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.4XX.result.next_scheduled_scan`; string, optional, nullable) — Next time this zone will be scanned by the Automatic SSL/TLS.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `success` (`ssl/-tls-mode-recommendation-ssl/-tls-recommendation.response.4XX.success`; boolean, required) — Indicates the API call's success or failure.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/recommendations/methods/get/index.md
