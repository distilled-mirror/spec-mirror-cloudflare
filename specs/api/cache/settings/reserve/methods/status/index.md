---
title: "Get Cache Reserve Clear"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Cache Reserve Clear

Path: API Reference › Cache › Settings › Reserve

`GET /zones/{zone_id}/cache/cache_reserve_clear`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/cache/cache_reserve_clear`

You can use Cache Reserve Clear to clear your Cache Reserve, but you must first disable Cache Reserve. In most cases, this will be accomplished within 24 hours. You cannot re-enable Cache Reserve while this process is ongoing. Keep in mind that you cannot undo or cancel this operation.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Settings Read`, `Zone Read`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-cache-settings-get-cache-reserve-clear.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf cache settings reserve status
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/cache/cache_reserve_clear \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cache.cacheReserve.status({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cache.cache_reserve.status(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cache"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Cache.CacheReserve.Status(context.TODO(), cache.CacheReserveStatusParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Get Cache Reserve Clear response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "end_ts": "2023-10-02T12:00:00.12345Z",
    "id": "cache_reserve_clear",
    "start_ts": "2023-10-02T10:00:00.12345Z",
    "state": "Completed"
  },
  "success": true
}
```

- `errors` (`zone-cache-settings-get-cache-reserve-clear.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-get-cache-reserve-clear.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-get-cache-reserve-clear.response.200.errors.message`; string, required)
- `messages` (`zone-cache-settings-get-cache-reserve-clear.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-get-cache-reserve-clear.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-get-cache-reserve-clear.response.200.messages.message`; string, required)
- `success` (`zone-cache-settings-get-cache-reserve-clear.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zone-cache-settings-get-cache-reserve-clear.response.200.result`; object, optional) — You can use Cache Reserve Clear to clear your Cache Reserve, but you must first disable Cache Reserve. In most cases, this will be accomplished within 24 hours. You cannot re-enable Cache Reserve while this process is ongoing. Keep in mind that you cannot undo or cancel this operation.
  - `id` (`zone-cache-settings-get-cache-reserve-clear.response.200.result.id`; string, required) — ID of the zone setting.
    - one of `"cache_reserve_clear"` · example: `"cache_reserve_clear"`
  - `start_ts` (`zone-cache-settings-get-cache-reserve-clear.response.200.result.start_ts`; string, required) — The time that the latest Cache Reserve Clear operation started.
    - format: `date-time` · example: `"2023-10-02T10:00:00.12345Z"`
  - `state` (`zone-cache-settings-get-cache-reserve-clear.response.200.result.state`; string, required) — The current state of the Cache Reserve Clear operation.
    - one of `"In-progress"`, `"Completed"` · example: `"In-progress"`
  - `modified_on` (`zone-cache-settings-get-cache-reserve-clear.response.200.result.modified_on`; string, optional, nullable) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `end_ts` (`zone-cache-settings-get-cache-reserve-clear.response.200.result.end_ts`; string, optional) — The time that the latest Cache Reserve Clear operation completed.
    - format: `date-time` · example: `"2023-10-02T12:00:00.12345Z"`

### 4XX

Get Cache Reserve Clear failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 1142,
      "message": "Unable to retrieve cache_reserve_clear setting value. The zone setting does not exist because you never performed a Cache Reserve Clear operation."
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`zone-cache-settings-get-cache-reserve-clear.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-cache-settings-get-cache-reserve-clear.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-cache-settings-get-cache-reserve-clear.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-cache-settings-get-cache-reserve-clear.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/settings/reserve/methods/status/index.md
