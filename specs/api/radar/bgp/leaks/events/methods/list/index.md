---
title: "Get BGP route leak events"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get BGP route leak events

Path: API Reference › Radar › BGP › Leaks › Events

`GET /radar/bgp/leaks/events`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/leaks/events`

Retrieves the BGP route leak events.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `page` (`radar-get-bgp-route-leak-events.query.page`; integer, optional) — Current page number, starting from 1.
  - minimum: `0` · default: `1`
- `per_page` (`radar-get-bgp-route-leak-events.query.per_page`; integer, optional) — Number of entries per page.
  - minimum: `0` · default: `50`
- `eventId` (`radar-get-bgp-route-leak-events.query.eventId`; integer, optional) — The unique identifier of a event.
- `leakAsn` (`radar-get-bgp-route-leak-events.query.leakAsn`; integer, optional) — The leaking AS of a route leak event.
- `involvedAsn` (`radar-get-bgp-route-leak-events.query.involvedAsn`; integer, optional) — ASN that is causing or affected by a route leak event.
- `involvedCountry` (`radar-get-bgp-route-leak-events.query.involvedCountry`; string, optional) — Country code of a involved ASN in a route leak event.
  - maxLength: `2` · minLength: `2` · example: `"PT"`
- `dateRange` (`radar-get-bgp-route-leak-events.query.dateRange`; string, optional) — Filters results by a relative date range ending at the current time. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`), e.g. `7d`. Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `3dcontrol` covers days -10 to -7, `7dcontrol` covers days -14 to -7, `28dcontrol` covers days -56 to -28, and `10dcontrol` covers days -24 to -14). Mutually exclusive with `dateStart`/`dateEnd`.
  - pattern: `^((([1-9]|[1-9][0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-4])[d](control)?)|(([1-9]|[1-4][0-9]|5[0-2])[w](control)?))$` · example: `"7d"`
- `dateStart` (`radar-get-bgp-route-leak-events.query.dateStart`; string, optional) — Start of the date range (inclusive). Alternative to `dateRange`; provide together with `dateEnd`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-bgp-route-leak-events.query.dateEnd`; string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `sortBy` (`radar-get-bgp-route-leak-events.query.sortBy`; string, optional) — Sorts results by the specified field.
  - one of `"ID"`, `"LEAKS"`, `"PEERS"`, `"PREFIXES"`, `"ORIGINS"`, `"TIME"` · example: `"TIME"`
- `sortOrder` (`radar-get-bgp-route-leak-events.query.sortOrder`; string, optional) — Sort order.
  - one of `"ASC"`, `"DESC"` · example: `"DESC"`
- `format` (`radar-get-bgp-route-leak-events.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp leaks events list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/leaks/events \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const eventListResponse of client.radar.bgp.leaks.events.list()) {
  console.log(eventListResponse.asn_info);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.radar.bgp.leaks.events.list()
page = page.result.items[0]
print(page.asn_info)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/radar"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Radar.BGP.Leaks.Events.List(context.TODO(), radar.BGPLeakEventListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "asn_info": [
      {
        "asn": 0,
        "country_code": "string",
        "org_name": "string"
      }
    ],
    "events": [
      {
        "countries": [
          "string"
        ],
        "detected_ts": "string",
        "finished": true,
        "id": 0,
        "leak_asn": 0,
        "leak_count": 0,
        "leak_seg": [
          0
        ],
        "leak_type": 0,
        "max_ts": "string",
        "min_ts": "string",
        "origin_count": 0,
        "peer_count": 0,
        "prefix_count": 0
      }
    ]
  },
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `result` (`radar-get-bgp-route-leak-events.response.200.result`; object, required)
  - `asn_info` (`radar-get-bgp-route-leak-events.response.200.result.asn_info`; array of object, required)
    - `asn` (`radar-get-bgp-route-leak-events.response.200.result.asn_info.asn`; integer, required)
    - `country_code` (`radar-get-bgp-route-leak-events.response.200.result.asn_info.country_code`; string, required)
    - `org_name` (`radar-get-bgp-route-leak-events.response.200.result.asn_info.org_name`; string, required)
  - `events` (`radar-get-bgp-route-leak-events.response.200.result.events`; array of object, required)
    - `countries` (`radar-get-bgp-route-leak-events.response.200.result.events.countries`; array of string, required)
    - `detected_ts` (`radar-get-bgp-route-leak-events.response.200.result.events.detected_ts`; string, required)
    - `finished` (`radar-get-bgp-route-leak-events.response.200.result.events.finished`; boolean, required)
    - `id` (`radar-get-bgp-route-leak-events.response.200.result.events.id`; integer, required)
    - `leak_asn` (`radar-get-bgp-route-leak-events.response.200.result.events.leak_asn`; integer, required)
    - `leak_count` (`radar-get-bgp-route-leak-events.response.200.result.events.leak_count`; integer, required)
    - `leak_seg` (`radar-get-bgp-route-leak-events.response.200.result.events.leak_seg`; array of integer, required)
    - `leak_type` (`radar-get-bgp-route-leak-events.response.200.result.events.leak_type`; integer, required)
    - `max_ts` (`radar-get-bgp-route-leak-events.response.200.result.events.max_ts`; string, required)
    - `min_ts` (`radar-get-bgp-route-leak-events.response.200.result.events.min_ts`; string, required)
    - `origin_count` (`radar-get-bgp-route-leak-events.response.200.result.events.origin_count`; integer, required)
    - `peer_count` (`radar-get-bgp-route-leak-events.response.200.result.events.peer_count`; integer, required)
    - `prefix_count` (`radar-get-bgp-route-leak-events.response.200.result.events.prefix_count`; integer, required)
- `result_info` (`radar-get-bgp-route-leak-events.response.200.result_info`; object, required)
  - `count` (`radar-get-bgp-route-leak-events.response.200.result_info.count`; integer, required)
  - `page` (`radar-get-bgp-route-leak-events.response.200.result_info.page`; integer, required)
  - `per_page` (`radar-get-bgp-route-leak-events.response.200.result_info.per_page`; integer, required)
  - `total_count` (`radar-get-bgp-route-leak-events.response.200.result_info.total_count`; integer, required)
- `success` (`radar-get-bgp-route-leak-events.response.200.success`; boolean, required)
  - example: `true`

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`radar-get-bgp-route-leak-events.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-route-leak-events.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-route-leak-events.response.400.result`; object, required)
- `success` (`radar-get-bgp-route-leak-events.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/leaks/events/methods/list/index.md
