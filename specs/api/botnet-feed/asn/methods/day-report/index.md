---
title: "Get daily report"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get daily report

Path: API Reference › Botnet Feed › ASN

`GET /accounts/{account_id}/botnet_feed/asn/{asn_id}/day_report`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/botnet_feed/asn/{asn_id}/day_report`

Gets all the data the botnet tracking database has for a given ASN registered to user account for given date. If no date is given, it will return results for the previous day.

Accepted token permissions (at least one required): `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`botnet-threat-feed-get-day-report.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `asn_id` (`botnet-threat-feed-get-day-report.path.asn_id`; integer, required)

## Query parameters

- `date` (`botnet-threat-feed-get-day-report.query.date`; string, optional)
  - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

## Code samples

### cf CLI

```cf
cf botnet-feed asn day-report <asn-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/botnet_feed/asn/$ASN_ID/day_report \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.botnetFeed.asn.dayReport(0, {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.cidr);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.botnet_feed.asn.day_report(
    asn_id=0,
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.cidr)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/botnet_feed"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.BotnetFeed.ASN.DayReport(
    context.TODO(),
    int64(0),
    botnet_feed.ASNDayReportParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.CIDR)
}

```

## Responses

### 200

Get botnet feed report for day

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "cidr": "1.1.1.1/32",
    "date": "2014-01-01T05:20:00.12345Z",
    "offense_count": 1000
  }
}
```

- `errors` (`botnet-threat-feed-get-day-report.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`botnet-threat-feed-get-day-report.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`botnet-threat-feed-get-day-report.response.200.errors.message`; string, required)
  - `documentation_url` (`botnet-threat-feed-get-day-report.response.200.errors.documentation_url`; string, optional)
  - `source` (`botnet-threat-feed-get-day-report.response.200.errors.source`; object, optional)
    - `pointer` (`botnet-threat-feed-get-day-report.response.200.errors.source.pointer`; string, optional)
- `messages` (`botnet-threat-feed-get-day-report.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`botnet-threat-feed-get-day-report.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`botnet-threat-feed-get-day-report.response.200.messages.message`; string, required)
  - `documentation_url` (`botnet-threat-feed-get-day-report.response.200.messages.documentation_url`; string, optional)
  - `source` (`botnet-threat-feed-get-day-report.response.200.messages.source`; object, optional)
    - `pointer` (`botnet-threat-feed-get-day-report.response.200.messages.source.pointer`; string, optional)
- `success` (`botnet-threat-feed-get-day-report.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`botnet-threat-feed-get-day-report.response.200.result`; object, optional)
  - `cidr` (`botnet-threat-feed-get-day-report.response.200.result.cidr`; string, optional)
    - example: `"1.1.1.1/32"`
  - `date` (`botnet-threat-feed-get-day-report.response.200.result.date`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `offense_count` (`botnet-threat-feed-get-day-report.response.200.result.offense_count`; integer, optional)
    - example: `1000`

### 4XX

Get botnet feed report for day response failure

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

- `errors` (`botnet-threat-feed-get-day-report.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`botnet-threat-feed-get-day-report.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`botnet-threat-feed-get-day-report.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`botnet-threat-feed-get-day-report.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/botnet-feed/asn/methods/day-report/index.md
