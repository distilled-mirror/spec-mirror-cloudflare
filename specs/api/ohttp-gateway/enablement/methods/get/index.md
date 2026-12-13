---
title: "Get OHTTP Gateway enablement"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get OHTTP Gateway enablement

Path: API Reference › OHTTP Gateway › Enablement

`GET /zones/{zone_id}/settings/ohttp-gateway`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/ohttp-gateway`

Returns the state of Oblivious HTTP enablement for the zone. Requires product subscription to call.

Accepted token permissions (at least one required): `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`ohttp-gateway-get-enablement.path.zone_id`; string, required) — The zone tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf ohttp-gateway enablement get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/ohttp-gateway \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const ohttpGateway = await client.zones.ohttpGateway.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(ohttpGateway);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
ohttp_gateway = client.zones.ohttp_gateway.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(ohttp_gateway)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zones"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  ohttpGateway, err := client.Zones.OhttpGateway.Get(context.TODO(), zones.OhttpGatewayGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ohttpGateway)
}

```

## Responses

### 200

The OHTTP Gateway enablement state for the zone.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": "on",
  "success": true
}
```

- `errors` (`ohttp-gateway-get-enablement.response.200.errors`; array of object, required) — List of errors, empty on success.
  - `code` (`ohttp-gateway-get-enablement.response.200.errors.code`; integer, required) — Numeric error code.
    - example: `1010`
  - `message` (`ohttp-gateway-get-enablement.response.200.errors.message`; string, required) — Human-readable error message.
    - example: `"upstream failure: could not enable OHTTP"`
- `messages` (`ohttp-gateway-get-enablement.response.200.messages`; array of object, required) — List of informational messages, empty on success.
  - example: `[]`
  - `code` (`ohttp-gateway-get-enablement.response.200.messages.code`; integer, required) — Numeric message code.
    - example: `0`
  - `message` (`ohttp-gateway-get-enablement.response.200.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`ohttp-gateway-get-enablement.response.200.result`; string, required)
  - one of `"on"`, `"off"`
- `success` (`ohttp-gateway-get-enablement.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`

### 400

Invalid translated account or zone identifier.

#### Example

```json
{
  "errors": [
    {
      "code": 1010,
      "message": "upstream failure: could not enable OHTTP"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": ""
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`ohttp-gateway-get-enablement.response.400.errors`; array of object, required)
  - `code` (`ohttp-gateway-get-enablement.response.400.errors.code`; integer, required) — Numeric error code.
    - example: `1010`
  - `message` (`ohttp-gateway-get-enablement.response.400.errors.message`; string, required) — Human-readable error message.
    - example: `"upstream failure: could not enable OHTTP"`
- `messages` (`ohttp-gateway-get-enablement.response.400.messages`; array of object, required)
  - `code` (`ohttp-gateway-get-enablement.response.400.messages.code`; integer, required) — Numeric message code.
    - example: `0`
  - `message` (`ohttp-gateway-get-enablement.response.400.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`ohttp-gateway-get-enablement.response.400.result`; object, required, nullable) — Always null for error responses.
- `success` (`ohttp-gateway-get-enablement.response.400.success`; boolean, required) — Always false for error responses.
  - example: `false`

### 403

The request is not authorized for this zone or entitlement.

#### Example

```json
{
  "errors": [
    {
      "code": 1010,
      "message": "upstream failure: could not enable OHTTP"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": ""
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`ohttp-gateway-get-enablement.response.403.errors`; array of object, required)
  - `code` (`ohttp-gateway-get-enablement.response.403.errors.code`; integer, required) — Numeric error code.
    - example: `1010`
  - `message` (`ohttp-gateway-get-enablement.response.403.errors.message`; string, required) — Human-readable error message.
    - example: `"upstream failure: could not enable OHTTP"`
- `messages` (`ohttp-gateway-get-enablement.response.403.messages`; array of object, required)
  - `code` (`ohttp-gateway-get-enablement.response.403.messages.code`; integer, required) — Numeric message code.
    - example: `0`
  - `message` (`ohttp-gateway-get-enablement.response.403.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`ohttp-gateway-get-enablement.response.403.result`; object, required, nullable) — Always null for error responses.
- `success` (`ohttp-gateway-get-enablement.response.403.success`; boolean, required) — Always false for error responses.
  - example: `false`

### 500

API dependency failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1010,
      "message": "upstream failure: could not enable OHTTP"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": ""
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`ohttp-gateway-get-enablement.response.500.errors`; array of object, required)
  - `code` (`ohttp-gateway-get-enablement.response.500.errors.code`; integer, required) — Numeric error code.
    - example: `1010`
  - `message` (`ohttp-gateway-get-enablement.response.500.errors.message`; string, required) — Human-readable error message.
    - example: `"upstream failure: could not enable OHTTP"`
- `messages` (`ohttp-gateway-get-enablement.response.500.messages`; array of object, required)
  - `code` (`ohttp-gateway-get-enablement.response.500.messages.code`; integer, required) — Numeric message code.
    - example: `0`
  - `message` (`ohttp-gateway-get-enablement.response.500.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`ohttp-gateway-get-enablement.response.500.result`; object, required, nullable) — Always null for error responses.
- `success` (`ohttp-gateway-get-enablement.response.500.success`; boolean, required) — Always false for error responses.
  - example: `false`

### 4XX

Failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 1010,
      "message": "upstream failure: could not enable OHTTP"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": ""
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`ohttp-gateway-get-enablement.response.4XX.errors`; array of object, required)
  - `code` (`ohttp-gateway-get-enablement.response.4XX.errors.code`; integer, required) — Numeric error code.
    - example: `1010`
  - `message` (`ohttp-gateway-get-enablement.response.4XX.errors.message`; string, required) — Human-readable error message.
    - example: `"upstream failure: could not enable OHTTP"`
- `messages` (`ohttp-gateway-get-enablement.response.4XX.messages`; array of object, required)
  - `code` (`ohttp-gateway-get-enablement.response.4XX.messages.code`; integer, required) — Numeric message code.
    - example: `0`
  - `message` (`ohttp-gateway-get-enablement.response.4XX.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`ohttp-gateway-get-enablement.response.4XX.result`; object, required, nullable) — Always null for error responses.
- `success` (`ohttp-gateway-get-enablement.response.4XX.success`; boolean, required) — Always false for error responses.
  - example: `false`

### 5XX

API dependency failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1010,
      "message": "upstream failure: could not enable OHTTP"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": ""
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`ohttp-gateway-get-enablement.response.5XX.errors`; array of object, required)
  - `code` (`ohttp-gateway-get-enablement.response.5XX.errors.code`; integer, required) — Numeric error code.
    - example: `1010`
  - `message` (`ohttp-gateway-get-enablement.response.5XX.errors.message`; string, required) — Human-readable error message.
    - example: `"upstream failure: could not enable OHTTP"`
- `messages` (`ohttp-gateway-get-enablement.response.5XX.messages`; array of object, required)
  - `code` (`ohttp-gateway-get-enablement.response.5XX.messages.code`; integer, required) — Numeric message code.
    - example: `0`
  - `message` (`ohttp-gateway-get-enablement.response.5XX.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`ohttp-gateway-get-enablement.response.5XX.result`; object, required, nullable) — Always null for error responses.
- `success` (`ohttp-gateway-get-enablement.response.5XX.success`; boolean, required) — Always false for error responses.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ohttp-gateway/enablement/methods/get/index.md
