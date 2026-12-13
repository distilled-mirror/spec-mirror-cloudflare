---
title: "List Instant Logs jobs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Instant Logs jobs

Path: API Reference › Logpush › Edge

`GET /zones/{zone_id}/logpush/edge/jobs`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/logpush/edge/jobs`

Lists Instant Logs jobs for a zone.

Accepted token permissions (at least one required): `Logs Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`get-zones-zone_id-logpush-edge-jobs.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf logpush edge get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/logpush/edge/jobs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const instantLogpushJob of client.logpush.edge.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(instantLogpushJob.session_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.logpush.edge.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.session_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/logpush"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Logpush.Edge.Get(context.TODO(), logpush.EdgeGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List Instant Logs jobs response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "destination_conf": "wss://logs.cloudflare.com/instant-logs/ws/sessions/99d471b1ca3c23cc8e30b6acec5db987",
      "fields": "ClientIP,ClientRequestHost,ClientRequestMethod,ClientRequestURI,EdgeEndTimestamp,EdgeResponseBytes,EdgeResponseStatus,EdgeStartTimestamp,RayID",
      "filter": "{\"where\":{\"and\":[{\"key\":\"ClientCountry\",\"operator\":\"neq\",\"value\":\"ca\"}]}}",
      "sample": 1,
      "session_id": "99d471b1ca3c23cc8e30b6acec5db987"
    }
  ]
}
```

- `errors` (`get-zones-zone_id-logpush-edge-jobs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-zones-zone_id-logpush-edge-jobs.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-zones-zone_id-logpush-edge-jobs.response.200.errors.message`; string, required)
  - `documentation_url` (`get-zones-zone_id-logpush-edge-jobs.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-zones-zone_id-logpush-edge-jobs.response.200.errors.source`; object, optional)
    - `pointer` (`get-zones-zone_id-logpush-edge-jobs.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-zones-zone_id-logpush-edge-jobs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-zones-zone_id-logpush-edge-jobs.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-zones-zone_id-logpush-edge-jobs.response.200.messages.message`; string, required)
  - `documentation_url` (`get-zones-zone_id-logpush-edge-jobs.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-zones-zone_id-logpush-edge-jobs.response.200.messages.source`; object, optional)
    - `pointer` (`get-zones-zone_id-logpush-edge-jobs.response.200.messages.source.pointer`; string, optional)
- `success` (`get-zones-zone_id-logpush-edge-jobs.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-zones-zone_id-logpush-edge-jobs.response.200.result`; array of object, optional)
  - `destination_conf` (`get-zones-zone_id-logpush-edge-jobs.response.200.result.destination_conf`; string, optional) — Unique WebSocket address that will receive messages from Cloudflare’s edge.
    - format: `uri` · maxLength: `4096` · example: `"wss://logs.cloudflare.com/instant-logs/ws/sessions/99d471b1ca3c23cc8e30b6acec5db987"`
  - `fields` (`get-zones-zone_id-logpush-edge-jobs.response.200.result.fields`; string, optional) — Comma-separated list of fields.
    - example: `"ClientIP,ClientRequestHost,ClientRequestMethod,ClientRequestURI,EdgeEndTimestamp,EdgeResponseBytes,EdgeResponseStatus,EdgeStartTimestamp,RayID"`
  - `filter` (`get-zones-zone_id-logpush-edge-jobs.response.200.result.filter`; string, optional) — Filters to drill down into specific events.
    - example: `"{\"where\":{\"and\":[{\"key\":\"ClientCountry\",\"operator\":\"neq\",\"value\":\"ca\"}]}}"`
  - `sample` (`get-zones-zone_id-logpush-edge-jobs.response.200.result.sample`; integer, optional) — The sample parameter is the sample rate of the records set by the client: "sample": 1 is 100% of records "sample": 10 is 10% and so on.
    - example: `1`
  - `session_id` (`get-zones-zone_id-logpush-edge-jobs.response.200.result.session_id`; string, optional) — Unique session id of the job.
    - example: `"99d471b1ca3c23cc8e30b6acec5db987"`

### 4XX

List Instant Logs jobs response failure.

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

- `errors` (`get-zones-zone_id-logpush-edge-jobs.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-zones-zone_id-logpush-edge-jobs.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-zones-zone_id-logpush-edge-jobs.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-zones-zone_id-logpush-edge-jobs.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logpush/edge/methods/get/index.md
