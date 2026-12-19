---
title: "Get BGP hijack events"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get BGP hijack events

Path: API Reference › Radar › BGP › Hijacks › Events

`GET /radar/bgp/hijacks/events`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/hijacks/events`

Retrieves the BGP hijack events.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `page` (`radar-get-bgp-hijacks-events.query.page`; integer, optional) — Current page number, starting from 1.
  - minimum: `0` · default: `1`
- `per_page` (`radar-get-bgp-hijacks-events.query.per_page`; integer, optional) — Number of entries per page.
  - minimum: `0` · default: `50`
- `eventId` (`radar-get-bgp-hijacks-events.query.eventId`; integer, optional) — The unique identifier of a event.
- `hijackerAsn` (`radar-get-bgp-hijacks-events.query.hijackerAsn`; integer, optional) — The potential hijacker AS of a BGP hijack event.
- `victimAsn` (`radar-get-bgp-hijacks-events.query.victimAsn`; integer, optional) — The potential victim AS of a BGP hijack event.
- `involvedAsn` (`radar-get-bgp-hijacks-events.query.involvedAsn`; integer, optional) — The potential hijacker or victim AS of a BGP hijack event.
- `involvedCountry` (`radar-get-bgp-hijacks-events.query.involvedCountry`; string, optional) — The country code of the potential hijacker or victim AS of a BGP hijack event.
  - maxLength: `2` · minLength: `2` · example: `"PT"`
- `prefix` (`radar-get-bgp-hijacks-events.query.prefix`; any of, optional)
  - example: `"1.1.1.0/24"`
  - any of the following: `string`, `string`
- `minConfidence` (`radar-get-bgp-hijacks-events.query.minConfidence`; integer, optional) — Filters events by minimum confidence score (1-4 low, 5-7 mid, 8+ high).
- `maxConfidence` (`radar-get-bgp-hijacks-events.query.maxConfidence`; integer, optional) — Filters events by maximum confidence score (1-4 low, 5-7 mid, 8+ high).
- `dateRange` (`radar-get-bgp-hijacks-events.query.dateRange`; string, optional) — Filters results by a relative date range ending at the current time. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`), e.g. `7d`. Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `3dcontrol` covers days -10 to -7, `7dcontrol` covers days -14 to -7, `28dcontrol` covers days -56 to -28, and `10dcontrol` covers days -24 to -14). Mutually exclusive with `dateStart`/`dateEnd`.
  - pattern: `^((([1-9]|[1-9][0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-4])[d](control)?)|(([1-9]|[1-4][0-9]|5[0-2])[w](control)?))$` · example: `"7d"`
- `dateStart` (`radar-get-bgp-hijacks-events.query.dateStart`; string, optional) — Start of the date range (inclusive). Alternative to `dateRange`; provide together with `dateEnd`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-bgp-hijacks-events.query.dateEnd`; string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `sortBy` (`radar-get-bgp-hijacks-events.query.sortBy`; string, optional) — Sorts results by the specified field.
  - one of `"ID"`, `"TIME"`, `"CONFIDENCE"` · example: `"TIME"`
- `sortOrder` (`radar-get-bgp-hijacks-events.query.sortOrder`; string, optional) — Sort order.
  - one of `"ASC"`, `"DESC"` · example: `"DESC"`
- `format` (`radar-get-bgp-hijacks-events.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp hijacks events list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/hijacks/events \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const eventListResponse of client.radar.bgp.hijacks.events.list()) {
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
page = client.radar.bgp.hijacks.events.list()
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
  page, err := client.Radar.BGP.Hijacks.Events.List(context.TODO(), radar.BGPHijackEventListParams{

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
        "confidence_score": 0,
        "duration": 0,
        "event_type": 0,
        "hijack_msgs_count": 0,
        "hijacker_asn": 0,
        "hijacker_country": "string",
        "id": 0,
        "is_stale": true,
        "max_hijack_ts": "string",
        "max_msg_ts": "string",
        "min_hijack_ts": "string",
        "on_going_count": 0,
        "peer_asns": [
          0
        ],
        "peer_ip_count": 0,
        "prefixes": [
          "string"
        ],
        "tags": [
          {
            "name": "string",
            "score": 0
          }
        ],
        "victim_asns": [
          0
        ],
        "victim_countries": [
          "string"
        ]
      }
    ],
    "total_monitors": 0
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

- `result` (`radar-get-bgp-hijacks-events.response.200.result`; object, required)
  - `asn_info` (`radar-get-bgp-hijacks-events.response.200.result.asn_info`; array of object, required)
    - `asn` (`radar-get-bgp-hijacks-events.response.200.result.asn_info.asn`; integer, required)
    - `country_code` (`radar-get-bgp-hijacks-events.response.200.result.asn_info.country_code`; string, required)
    - `org_name` (`radar-get-bgp-hijacks-events.response.200.result.asn_info.org_name`; string, required)
  - `events` (`radar-get-bgp-hijacks-events.response.200.result.events`; array of object, required)
    - `confidence_score` (`radar-get-bgp-hijacks-events.response.200.result.events.confidence_score`; integer, required)
    - `duration` (`radar-get-bgp-hijacks-events.response.200.result.events.duration`; integer, required)
    - `event_type` (`radar-get-bgp-hijacks-events.response.200.result.events.event_type`; integer, required)
    - `hijack_msgs_count` (`radar-get-bgp-hijacks-events.response.200.result.events.hijack_msgs_count`; integer, required)
    - `hijacker_asn` (`radar-get-bgp-hijacks-events.response.200.result.events.hijacker_asn`; integer, required)
    - `hijacker_country` (`radar-get-bgp-hijacks-events.response.200.result.events.hijacker_country`; string, required)
    - `id` (`radar-get-bgp-hijacks-events.response.200.result.events.id`; integer, required)
    - `is_stale` (`radar-get-bgp-hijacks-events.response.200.result.events.is_stale`; boolean, required)
    - `max_hijack_ts` (`radar-get-bgp-hijacks-events.response.200.result.events.max_hijack_ts`; string, required)
    - `max_msg_ts` (`radar-get-bgp-hijacks-events.response.200.result.events.max_msg_ts`; string, required)
    - `min_hijack_ts` (`radar-get-bgp-hijacks-events.response.200.result.events.min_hijack_ts`; string, required)
    - `on_going_count` (`radar-get-bgp-hijacks-events.response.200.result.events.on_going_count`; integer, required)
    - `peer_asns` (`radar-get-bgp-hijacks-events.response.200.result.events.peer_asns`; array of integer, required)
    - `peer_ip_count` (`radar-get-bgp-hijacks-events.response.200.result.events.peer_ip_count`; integer, required)
    - `prefixes` (`radar-get-bgp-hijacks-events.response.200.result.events.prefixes`; array of string, required)
    - `tags` (`radar-get-bgp-hijacks-events.response.200.result.events.tags`; array of object, required)
      - `name` (`radar-get-bgp-hijacks-events.response.200.result.events.tags.name`; string, required)
      - `score` (`radar-get-bgp-hijacks-events.response.200.result.events.tags.score`; integer, required)
    - `victim_asns` (`radar-get-bgp-hijacks-events.response.200.result.events.victim_asns`; array of integer, required)
    - `victim_countries` (`radar-get-bgp-hijacks-events.response.200.result.events.victim_countries`; array of string, required)
  - `total_monitors` (`radar-get-bgp-hijacks-events.response.200.result.total_monitors`; integer, required)
- `result_info` (`radar-get-bgp-hijacks-events.response.200.result_info`; object, required)
  - `count` (`radar-get-bgp-hijacks-events.response.200.result_info.count`; integer, required)
  - `page` (`radar-get-bgp-hijacks-events.response.200.result_info.page`; integer, required)
  - `per_page` (`radar-get-bgp-hijacks-events.response.200.result_info.per_page`; integer, required)
  - `total_count` (`radar-get-bgp-hijacks-events.response.200.result_info.total_count`; integer, required)
- `success` (`radar-get-bgp-hijacks-events.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-hijacks-events.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-hijacks-events.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-hijacks-events.response.400.result`; object, required)
- `success` (`radar-get-bgp-hijacks-events.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/hijacks/events/methods/list/index.md
