---
title: "Get current aggregated analytics"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get current aggregated analytics

Path: API Reference › Spectrum › Analytics › Aggregates › Currents

`GET /zones/{zone_id}/spectrum/analytics/aggregate/current`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/spectrum/analytics/aggregate/current`

Retrieves analytics aggregated from the last minute of usage on Spectrum applications underneath a given zone.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Analytics Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `appID` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.query.appID`; string, optional) — Comma-delimited list of Spectrum Application Id(s). If provided, the response will be limited to Spectrum Application Id(s) that match.
  - example: `"ea95132c15732412d22c1476fa83f27a,d122c5f4bb71e25cc9e86ab43b142e2f"`
- `colo_name` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.query.colo_name`; string, optional) — Co-location identifier.
  - maxLength: `3` · example: `"PDX"`

## Code samples

### cf CLI

```cf
cf spectrum analytics aggregates currents get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/spectrum/analytics/aggregate/current \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const currents = await client.spectrum.analytics.aggregates.currents.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(currents);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
currents = client.spectrum.analytics.aggregates.currents.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(currents)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/spectrum"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  currents, err := client.Spectrum.Analytics.Aggregates.Currents.Get(context.TODO(), spectrum.AnalyticsAggregateCurrentGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", currents)
}

```

## Responses

### 200

Get current aggregated analytics response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "appID": "023e105f4ecef8ad9ca31a8372d0c353",
      "bytesEgress": 0,
      "bytesIngress": 0,
      "connections": 0,
      "durationAvg": 0
    }
  ]
}
```

- `errors` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.errors.message`; string, required)
  - `documentation_url` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.errors.documentation_url`; string, optional)
  - `source` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.errors.source`; object, optional)
    - `pointer` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.errors.source.pointer`; string, optional)
- `messages` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.messages.message`; string, required)
  - `documentation_url` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.messages.documentation_url`; string, optional)
  - `source` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.messages.source`; object, optional)
    - `pointer` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.messages.source.pointer`; string, optional)
- `success` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.result`; array of object, optional)
  - `appID` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.result.appID`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `bytesEgress` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.result.bytesEgress`; number, required) — Number of bytes sent.
  - `bytesIngress` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.result.bytesIngress`; number, required) — Number of bytes received.
  - `connections` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.result.connections`; number, required) — Number of connections.
  - `durationAvg` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.200.result.durationAvg`; number, required) — Average duration of connections.

### 4XX

Get current aggregated analytics response failure.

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

- `errors` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`spectrum-aggregate-analytics-get-current-aggregated-analytics.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/spectrum/analytics/aggregates/currents/methods/get/index.md
