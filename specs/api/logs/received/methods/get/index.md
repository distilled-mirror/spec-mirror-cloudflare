---
title: "Get logs received"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get logs received

Path: API Reference › Logs › Received

`GET /zones/{zone_id}/logs/received`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/logs/received`

The `/received` api route allows customers to retrieve their edge HTTP logs. The basic access pattern is "give me all the logs for zone Z for minute M", where the minute M refers to the time records were received at Cloudflare's central data center. `start` is inclusive, and `end` is exclusive. Because of that, to get all data, at minutely cadence, starting at 10AM, the proper values are: `start=2018-05-20T10:00:00Z&end=2018-05-20T10:01:00Z`, then `start=2018-05-20T10:01:00Z&end=2018-05-20T10:02:00Z` and so on; the overlap will be handled properly.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Logs Write`, `Logs Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`get-zones-zone_id-logs-received.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `end` (`get-zones-zone_id-logs-received.query.end`; any of, required) — Sets the (exclusive) end of the requested time frame. This can be a unix timestamp (in seconds or nanoseconds), or an absolute timestamp that conforms to RFC 3339. `end` must be at least five minutes earlier than now and must be later than `start`. Difference between `start` and `end` must be not greater than one hour.
  - example: `"2018-05-20T10:01:00Z"`
  - any of the following: `string`, `integer`
- `start` (`get-zones-zone_id-logs-received.query.start`; any of, optional) — Sets the (inclusive) beginning of the requested time frame. This can be a unix timestamp (in seconds or nanoseconds), or an absolute timestamp that conforms to RFC 3339. At this point in time, it cannot exceed a time in the past greater than seven days.
  - example: `"2018-05-20T10:00:00Z"`
  - any of the following: `string`, `integer`
- `fields` (`get-zones-zone_id-logs-received.query.fields`; string, optional) — The `/received` route by default returns a limited set of fields, and allows customers to override the default field set by specifying individual fields. The reasons for this are: 1. Most customers require only a small subset of fields, but that subset varies from customer to customer; 2. Flat schema is much easier to work with downstream (importing into BigTable etc); 3. Performance (time to process, file size). If `?fields=` is not specified, default field set is returned. This default field set may change at any time. When `?fields=` is provided, each record is returned with the specified fields. `fields` must be specified as a comma separated list without any whitespaces, and all fields must exist. The order in which fields are specified does not matter, and the order of fields in the response is not specified.
  - example: `"ClientIP,RayID,EdgeStartTimestamp"`
- `sample` (`get-zones-zone_id-logs-received.query.sample`; number, optional) — When `?sample=` is provided, a sample of matching records is returned. If `sample=0.1` then 10% of records will be returned. Sampling is random: repeated calls will not only return different records, but likely will also vary slightly in number of returned records. When `?count=` is also specified, `count` is applied to the number of returned records, not the sampled records. So, with `sample=0.05` and `count=7`, when there is a total of 100 records available, approximately five will be returned. When there are 1000 records, seven will be returned. When there are 10,000 records, seven will be returned.
  - maximum: `1` · minimum: `0` · example: `0.1`
- `count` (`get-zones-zone_id-logs-received.query.count`; integer, optional) — When `?count=` is provided, the response will contain up to `count` results. Since results are not sorted, you are likely to get different data for repeated requests. `count` must be an integer > 0.
  - minimum: `1`
- `timestamps` (`get-zones-zone_id-logs-received.query.timestamps`; string, optional) — By default, timestamps in responses are returned as Unix nanosecond integers. The `?timestamps=` argument can be set to change the format in which response timestamps are returned. Possible values are: `unix`, `unixnano`, `rfc3339`. Note that `unix` and `unixnano` return timestamps as integers; `rfc3339` returns timestamps as strings.
  - one of `"unix"`, `"unixnano"`, `"rfc3339"` · default: `"unixnano"` · example: `"unixnano"`

## Code samples

### cf CLI

```cf
cf logs received get \
    --end <end>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/logs/received \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "end=$END"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const received = await client.logs.received.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  end: '2018-05-20T10:01:00Z',
});

console.log(received);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
received = client.logs.received.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    end="2018-05-20T10:01:00Z",
)
print(received)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/logs"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/shared"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  received, err := client.Logs.Received.Get(context.TODO(), logs.ReceivedGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    End: cloudflare.F[logs.ReceivedGetParamsEndUnion](shared.UnionString("2018-05-20T10:01:00Z")),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", received)
}

```

## Responses

### 200

Get logs received response

#### Example

```json
"{\"ClientIP\":\"192.0.2.1\",\"RayID\":\"41ddf1740f67442d\",\"EdgeStartTimestamp\":1526810289280000000}\n{\"ClientIP\":\"192.0.2.1\",\"RayID\":\"41ddf1740f67442d\",\"EdgeStartTimestamp\":1526810289280000000}\n{\"ClientIP\":\"192.0.2.1\",\"RayID\":\"41ddf1740f67442d\",\"EdgeStartTimestamp\":1526810289280000000}"
```

Any of the following:

- `string`
- `object`

### 4XX

Get logs received response failure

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

- `errors` (`get-zones-zone_id-logs-received.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-zones-zone_id-logs-received.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-zones-zone_id-logs-received.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-zones-zone_id-logs-received.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logs/received/methods/get/index.md
