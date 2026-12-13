---
title: "Get logs RayIDs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get logs RayIDs

Path: API Reference › Logs › Rayid

`GET /zones/{zone_id}/logs/rayids/{ray_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/logs/rayids/{ray_id}`

The `/rayids` api route allows lookups by specific rayid. The rayids route will return zero, one, or more records (ray ids are not unique).

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Logs Write`, `Logs Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`get-zones-zone_id-logs-rayids-ray_id.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `ray_id` (`get-zones-zone_id-logs-rayids-ray_id.path.ray_id`; string, required) — Ray identifier.
  - maxLength: `16` · example: `"41ddf1740f67442d"`

## Query parameters

- `fields` (`get-zones-zone_id-logs-rayids-ray_id.query.fields`; string, optional) — The `/received` route by default returns a limited set of fields, and allows customers to override the default field set by specifying individual fields. The reasons for this are: 1. Most customers require only a small subset of fields, but that subset varies from customer to customer; 2. Flat schema is much easier to work with downstream (importing into BigTable etc); 3. Performance (time to process, file size). If `?fields=` is not specified, default field set is returned. This default field set may change at any time. When `?fields=` is provided, each record is returned with the specified fields. `fields` must be specified as a comma separated list without any whitespaces, and all fields must exist. The order in which fields are specified does not matter, and the order of fields in the response is not specified.
  - example: `"ClientIP,RayID,EdgeStartTimestamp"`
- `timestamps` (`get-zones-zone_id-logs-rayids-ray_id.query.timestamps`; string, optional) — By default, timestamps in responses are returned as Unix nanosecond integers. The `?timestamps=` argument can be set to change the format in which response timestamps are returned. Possible values are: `unix`, `unixnano`, `rfc3339`. Note that `unix` and `unixnano` return timestamps as integers; `rfc3339` returns timestamps as strings.
  - one of `"unix"`, `"unixnano"`, `"rfc3339"` · default: `"unixnano"` · example: `"unixnano"`

## Code samples

### cf CLI

```cf
cf logs rayid get <ray-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/logs/rayids/$RAY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const RayID = await client.logs.RayID.get('41ddf1740f67442d', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(RayID);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
rayid = client.logs.rayid.get(
    rayid="41ddf1740f67442d",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(rayid)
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
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  RayID, err := client.Logs.RayID.Get(
    context.TODO(),
    "41ddf1740f67442d",
    logs.RayIDGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", RayID)
}

```

## Responses

### 200

Get logs RayIDs response

#### Example

```json
"{\"ClientIP\":\"192.0.2.1\",\"RayID\":\"41ddf1740f67442d\",\"EdgeStartTimestamp\":1526810289280000000}\n{\"ClientIP\":\"192.0.2.1\",\"RayID\":\"41ddf1740f67442d\",\"EdgeStartTimestamp\":1526810289280000000}\n{\"ClientIP\":\"192.0.2.1\",\"RayID\":\"41ddf1740f67442d\",\"EdgeStartTimestamp\":1526810289280000000}"
```

Any of the following:

- `string`
- `object`

### 4XX

Get logs RayIDs response failure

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

- `errors` (`get-zones-zone_id-logs-rayids-ray_id.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-zones-zone_id-logs-rayids-ray_id.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-zones-zone_id-logs-rayids-ray_id.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-zones-zone_id-logs-rayids-ray_id.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logs/rayid/methods/get/index.md
