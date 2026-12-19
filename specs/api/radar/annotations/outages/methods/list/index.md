---
title: "Get latest Internet outages and anomalies"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get latest Internet outages and anomalies

Path: API Reference › Radar › Annotations › Outages

`GET /radar/annotations/outages`

URL: `https://api.cloudflare.com/client/v4/radar/annotations/outages`

Retrieves the latest Internet outages and anomalies.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `limit` (`radar-get-annotations-outages.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `offset` (`radar-get-annotations-outages.query.offset`; integer, optional) — Skips the specified number of objects before fetching the results.
  - minimum: `0` · example: `0`
- `dateRange` (`radar-get-annotations-outages.query.dateRange`; string, optional) — Filters results by a relative date range ending at the current time. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`), e.g. `7d`. Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `3dcontrol` covers days -10 to -7, `7dcontrol` covers days -14 to -7, `28dcontrol` covers days -56 to -28, and `10dcontrol` covers days -24 to -14). Mutually exclusive with `dateStart`/`dateEnd`.
  - pattern: `^((([1-9]|[1-9][0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-4])[d](control)?)|(([1-9]|[1-4][0-9]|5[0-2])[w](control)?))$` · example: `"7d"`
- `dateStart` (`radar-get-annotations-outages.query.dateStart`; string, optional) — Start of the date range (inclusive). Alternative to `dateRange`; provide together with `dateEnd`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-annotations-outages.query.dateEnd`; string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `dataSource` (`radar-get-annotations-outages.query.dataSource`; string, optional) — Filters results by data source.
  - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"` · example: `"ALL"`
- `outageType` (`radar-get-annotations-outages.query.outageType`; string, optional) — Filters results by outage type.
  - one of `"NATIONWIDE"`, `"REGIONAL"`, `"NETWORK"`, `"PLATFORM"`
- `outageCause` (`radar-get-annotations-outages.query.outageCause`; string, optional) — Filters results by outage cause.
  - one of `"BLOCKING"`, `"CABLE_CUT"`, `"CYBERATTACK"`, `"DNS"`, `"FIRE"`, `"GOVERNMENT_DIRECTED"`, `"MAINTENANCE"`, `"MECHANICAL"`, `"MILITARY_ACTION"`, `"MISCONFIGURATION"`, `"NATURAL_DISASTER"`, `"NETWORK_PROBLEM"`, `"POWER_OUTAGE"`, `"SOFTWARE"`, `"TECHNICAL_PROBLEM"`, `"UNKNOWN"`, `"WEATHER"`
- `tags` (`radar-get-annotations-outages.query.tags`; array of string, optional) — Filters results by annotation tag. Matches annotations carrying at least one of the given tags.
- `query` (`radar-get-annotations-outages.query.query`; string, optional) — Filters results by a free-text match on the annotation description, id, or linked entities (location, ASN, origin).
  - maxLength: `100` · example: `"portugal"`
- `asn` (`radar-get-annotations-outages.query.asn`; integer, optional) — Filters results by Autonomous System. Specify a single Autonomous System Number (ASN) as integer.
  - example: `174`
- `location` (`radar-get-annotations-outages.query.location`; string, optional) — Filters results by location. Specify an alpha-2 location code.
  - maxLength: `2` · minLength: `2` · example: `"US"`
- `geoId` (`radar-get-annotations-outages.query.geoId`; string, optional) — Filters results by geolocation. Refer to [GeoNames](https://download.geonames.org/export/dump/readme.txt).
  - maxLength: `100` · example: `"3190509"`
- `origin` (`radar-get-annotations-outages.query.origin`; string, optional) — Filters results by origin.
  - maxLength: `100` · example: `"amazon-us-east-1"`
- `tld` (`radar-get-annotations-outages.query.tld`; string, optional) — Filters results by top-level domain.
  - maxLength: `63` · minLength: `2` · pattern: `^[a-z0-9](?:[a-z0-9-]*[a-z0-9])$` · example: `"com"`
- `ca` (`radar-get-annotations-outages.query.ca`; string, optional) — Filters results by certificate authority.
  - maxLength: `100`
- `log` (`radar-get-annotations-outages.query.log`; string, optional) — Filters results by certificate log.
  - maxLength: `100`
- `bot` (`radar-get-annotations-outages.query.bot`; string, optional) — Filters results by bot.
  - maxLength: `100` · example: `"gptbot"`
- `format` (`radar-get-annotations-outages.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar annotations outages list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/annotations/outages \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const outage = await client.radar.annotations.outages.get();

console.log(outage.annotations);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
outage = client.radar.annotations.outages.get()
print(outage.annotations)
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
  outage, err := client.Radar.Annotations.Outages.Get(context.TODO(), radar.AnnotationOutageGetParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", outage.Annotations)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "annotations": [
      {
        "asns": [
          189
        ],
        "asnsDetails": [
          {
            "asn": "189",
            "location": {
              "code": "US",
              "name": "United States"
            },
            "name": "LUMEN-LEGACY-L3-PARTITION"
          }
        ],
        "dataSource": "ALL",
        "description": "example",
        "endDate": "2019-08-24T14:15:22Z",
        "entities": [
          {
            "entityLocation": "PT",
            "entityName": "GPTBot",
            "entityType": "BOT",
            "entityValue": "gptbot"
          }
        ],
        "eventType": "OUTAGE",
        "geoIds": [
          "2267057"
        ],
        "id": "550",
        "linkedUrl": "http://example.com",
        "locations": [
          "US"
        ],
        "locationsDetails": [
          {
            "code": "US",
            "name": "United States"
          }
        ],
        "origins": [
          "amazon-us-east-1"
        ],
        "originsDetails": [
          {
            "name": "us-east-1 Amazon Web Services",
            "origin": "amazon-us-east-1"
          }
        ],
        "outage": {
          "outageCause": "CABLE_CUT",
          "outageType": "NATIONWIDE"
        },
        "scope": "Colima, Michoacán, México",
        "startDate": "2019-08-24T14:15:22Z",
        "tags": [
          "string"
        ]
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-annotations-outages.response.200.result`; object, required)
  - `annotations` (`radar-get-annotations-outages.response.200.result.annotations`; array of object, required)
    - `asns` (`radar-get-annotations-outages.response.200.result.annotations.asns`; array of integer, required)
    - `asnsDetails` (`radar-get-annotations-outages.response.200.result.annotations.asnsDetails`; array of object, required)
      - `asn` (`radar-get-annotations-outages.response.200.result.annotations.asnsDetails.asn`; string, required)
        - example: `"189"`
      - `location` (`radar-get-annotations-outages.response.200.result.annotations.asnsDetails.location`; object, required, nullable)
        - `code` (`radar-get-annotations-outages.response.200.result.annotations.asnsDetails.location.code`; string, required)
          - example: `"US"`
        - `name` (`radar-get-annotations-outages.response.200.result.annotations.asnsDetails.location.name`; string, required)
          - example: `"United States"`
      - `name` (`radar-get-annotations-outages.response.200.result.annotations.asnsDetails.name`; string, required, nullable)
        - example: `"LUMEN-LEGACY-L3-PARTITION"`
    - `dataSource` (`radar-get-annotations-outages.response.200.result.annotations.dataSource`; string, required)
      - example: `"ALL"`
    - `description` (`radar-get-annotations-outages.response.200.result.annotations.description`; string, required, nullable)
      - example: `"example"`
    - `endDate` (`radar-get-annotations-outages.response.200.result.annotations.endDate`; string, required, nullable)
      - format: `date-time`
    - `entities` (`radar-get-annotations-outages.response.200.result.annotations.entities`; array of object, required)
      - `entityLocation` (`radar-get-annotations-outages.response.200.result.annotations.entities.entityLocation`; string, required, nullable) — Alpha-2 code of the country the entity belongs to (GEOLOCATION and AS entities only).
        - example: `"PT"`
      - `entityName` (`radar-get-annotations-outages.response.200.result.annotations.entities.entityName`; string, required, nullable)
        - example: `"GPTBot"`
      - `entityType` (`radar-get-annotations-outages.response.200.result.annotations.entities.entityType`; string, required)
        - example: `"BOT"`
      - `entityValue` (`radar-get-annotations-outages.response.200.result.annotations.entities.entityValue`; string, required)
        - example: `"gptbot"`
    - `eventType` (`radar-get-annotations-outages.response.200.result.annotations.eventType`; string, required)
      - example: `"OUTAGE"`
    - `geoIds` (`radar-get-annotations-outages.response.200.result.annotations.geoIds`; array of string, required)
    - `id` (`radar-get-annotations-outages.response.200.result.annotations.id`; string, required)
      - example: `"550"`
    - `linkedUrl` (`radar-get-annotations-outages.response.200.result.annotations.linkedUrl`; string, required, nullable)
      - example: `"http://example.com"`
    - `locations` (`radar-get-annotations-outages.response.200.result.annotations.locations`; array of string, required)
    - `locationsDetails` (`radar-get-annotations-outages.response.200.result.annotations.locationsDetails`; array of object, required)
      - `code` (`radar-get-annotations-outages.response.200.result.annotations.locationsDetails.code`; string, required)
        - example: `"US"`
      - `name` (`radar-get-annotations-outages.response.200.result.annotations.locationsDetails.name`; string, required)
        - example: `"United States"`
    - `origins` (`radar-get-annotations-outages.response.200.result.annotations.origins`; array of string, required)
    - `originsDetails` (`radar-get-annotations-outages.response.200.result.annotations.originsDetails`; array of object, required)
      - `name` (`radar-get-annotations-outages.response.200.result.annotations.originsDetails.name`; string, required, nullable)
        - example: `"us-east-1 Amazon Web Services"`
      - `origin` (`radar-get-annotations-outages.response.200.result.annotations.originsDetails.origin`; string, required)
        - example: `"amazon-us-east-1"`
    - `outage` (`radar-get-annotations-outages.response.200.result.annotations.outage`; object, required, nullable)
      - `outageCause` (`radar-get-annotations-outages.response.200.result.annotations.outage.outageCause`; string, required)
        - example: `"CABLE_CUT"`
      - `outageType` (`radar-get-annotations-outages.response.200.result.annotations.outage.outageType`; string, required)
        - example: `"NATIONWIDE"`
    - `scope` (`radar-get-annotations-outages.response.200.result.annotations.scope`; string, required, nullable)
      - example: `"Colima, Michoacán, México"`
    - `startDate` (`radar-get-annotations-outages.response.200.result.annotations.startDate`; string, required)
      - format: `date-time`
    - `tags` (`radar-get-annotations-outages.response.200.result.annotations.tags`; array of string, required)
- `success` (`radar-get-annotations-outages.response.200.success`; boolean, required)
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

- `errors` (`radar-get-annotations-outages.response.400.errors`; array of object, required)
  - `message` (`radar-get-annotations-outages.response.400.errors.message`; string, required)
- `result` (`radar-get-annotations-outages.response.400.result`; object, required)
- `success` (`radar-get-annotations-outages.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/annotations/outages/methods/list/index.md
