---
title: "Get AS rankings by botnet threat feed activity"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get AS rankings by botnet threat feed activity

Path: API Reference › Radar › Entities › ASNs

`GET /radar/entities/asns/botnet_threat_feed`

URL: `https://api.cloudflare.com/client/v4/radar/entities/asns/botnet_threat_feed`

Retrieves a ranked list of Autonomous Systems based on their presence in the Cloudflare Botnet Threat Feed. Rankings can be sorted by offense count or number of bad IPs. Optionally compare to a previous date to see rank changes.

Accepted token permissions (at least one required): `User Details Write`, `User Details Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Query parameters

- `limit` (`radar-get-as-botnet-threat-feed.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `offset` (`radar-get-as-botnet-threat-feed.query.offset`; integer, optional) — Skips the specified number of objects before fetching the results.
  - minimum: `0` · example: `0`
- `metric` (`radar-get-as-botnet-threat-feed.query.metric`; string, optional) — Metric to rank ASNs by.
  - one of `"OFFENSE_COUNT"`, `"NUMBER_OF_OFFENDING_IPS"` · default: `"NUMBER_OF_OFFENDING_IPS"`
- `date` (`radar-get-as-botnet-threat-feed.query.date`; string, optional) — The date to retrieve (YYYY-MM-DD format). If not specified, returns the most recent available data. Note: This is the date the report was generated. The report is generated from information collected from the previous day (e.g., the 2026-02-23 entry contains data from 2026-02-22).
  - format: `date` · example: `"2026-02-04"`
- `compareDateRange` (`radar-get-as-botnet-threat-feed.query.compareDateRange`; string, optional) — Relative date range for rank change comparison (e.g., "1d", "7d", "30d").
  - pattern: `^([1-9][0-9]?|[1-9][0-9]{1,2}|3[0-5][0-9]|36[0-4])d|([1-9]|[1-4][0-9]|5[0-2])w$` · example: `"7d"`
- `location` (`radar-get-as-botnet-threat-feed.query.location`; string, optional) — Filters results by location. Specify an alpha-2 location code.
  - maxLength: `2` · minLength: `2` · example: `"US"`
- `asn` (`radar-get-as-botnet-threat-feed.query.asn`; array of string, optional) — Filters results by Autonomous System. Specify one or more Autonomous System Numbers (ASNs) as a comma-separated list. Prefix with `-` to exclude ASNs from results. For example, `-174, 3356` excludes results from AS174, but includes results from AS3356.
  - example: `"15169"`
- `sortOrder` (`radar-get-as-botnet-threat-feed.query.sortOrder`; string, optional) — Sort order.
  - one of `"ASC"`, `"DESC"` · example: `"desc"`
- `format` (`radar-get-as-botnet-threat-feed.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"json"`

## Code samples

### cf CLI

```cf
cf radar entities asns botnet-threat-feed
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/entities/asns/botnet_threat_feed \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.entities.asns.botnetThreatFeed();

console.log(response.ases);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.entities.asns.botnet_threat_feed()
print(response.ases)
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
  response, err := client.Radar.Entities.ASNs.BotnetThreatFeed(context.TODO(), radar.EntityASNBotnetThreatFeedParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Ases)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "ases": [
      {
        "asn": 4134,
        "country": "CN",
        "name": "CHINANET-BACKBONE",
        "rank": 1,
        "rankChange": -2
      }
    ],
    "meta": {
      "compareDate": "2026-01-28T00:00:00Z",
      "date": "2026-02-04T00:00:00Z",
      "total": 50
    }
  },
  "success": true
}
```

- `result` (`radar-get-as-botnet-threat-feed.response.200.result`; object, required)
  - `ases` (`radar-get-as-botnet-threat-feed.response.200.result.ases`; array of object, required)
    - `asn` (`radar-get-as-botnet-threat-feed.response.200.result.ases.asn`; integer, required)
      - example: `4134`
    - `country` (`radar-get-as-botnet-threat-feed.response.200.result.ases.country`; string, required)
      - example: `"CN"`
    - `name` (`radar-get-as-botnet-threat-feed.response.200.result.ases.name`; string, required)
      - example: `"CHINANET-BACKBONE"`
    - `rank` (`radar-get-as-botnet-threat-feed.response.200.result.ases.rank`; integer, required)
      - example: `1`
    - `rankChange` (`radar-get-as-botnet-threat-feed.response.200.result.ases.rankChange`; integer, optional)
      - example: `-2`
  - `meta` (`radar-get-as-botnet-threat-feed.response.200.result.meta`; object, required)
    - `date` (`radar-get-as-botnet-threat-feed.response.200.result.meta.date`; string, required)
      - example: `"2026-02-04T00:00:00Z"`
    - `total` (`radar-get-as-botnet-threat-feed.response.200.result.meta.total`; integer, required)
      - example: `50`
    - `compareDate` (`radar-get-as-botnet-threat-feed.response.200.result.meta.compareDate`; string, optional)
      - example: `"2026-01-28T00:00:00Z"`
- `success` (`radar-get-as-botnet-threat-feed.response.200.success`; boolean, required)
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

- `errors` (`radar-get-as-botnet-threat-feed.response.400.errors`; array of object, required)
  - `message` (`radar-get-as-botnet-threat-feed.response.400.errors.message`; string, required)
- `result` (`radar-get-as-botnet-threat-feed.response.400.result`; object, required)
- `success` (`radar-get-as-botnet-threat-feed.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/entities/asns/methods/botnet-threat-feed/index.md
