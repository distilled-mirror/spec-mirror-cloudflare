---
title: "List fields"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List fields

Path: API Reference › Logs › Received › Fields

`GET /zones/{zone_id}/logs/received/fields`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/logs/received/fields`

Lists all fields available. The response is json object with key-value pairs, where keys are field names, and values are descriptions.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Logs Write`, `Logs Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`get-zones-zone_id-logs-received-fields.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf logs received fields get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/logs/received/fields \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const field = await client.logs.received.fields.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(field.key);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
field = client.logs.received.fields.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(field.key)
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
  field, err := client.Logs.Received.Fields.Get(context.TODO(), logs.ReceivedFieldGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", field.Key)
}

```

## Responses

### 200

List fields response

#### Example

```json
{
  "key": "value"
}
```

- `key` (`get-zones-zone_id-logs-received-fields.response.200.key`; string, optional)
  - example: `"value"`

### 4XX

List fields response failure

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

- `errors` (`get-zones-zone_id-logs-received-fields.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-zones-zone_id-logs-received-fields.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-zones-zone_id-logs-received-fields.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-zones-zone_id-logs-received-fields.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logs/received/fields/methods/get/index.md
