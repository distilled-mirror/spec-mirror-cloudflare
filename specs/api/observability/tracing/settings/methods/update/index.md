---
title: "Update zone tracing settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update zone tracing settings

Path: API Reference › Observability › Tracing › Settings

`PATCH /zones/{zone_id}/observability/tracing/settings`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/observability/tracing/settings`

Update the zone-level Cloudflare Traces settings.

Accepted token permissions (at least one required): `Zone Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `zone_id` (`zone.observability.tracing.settings.update.path.zone_id`; string, required) — Specify the zone ID.

## Request body

_Required._

Update zone tracing settings

- `destinations` (`zone.observability.tracing.settings.update.destinations`; array of string, optional) — Up to 100 OpenTelemetry destination identifiers that receive traces.
  - maxLength: `256` · minLength: `1`
- `enabled` (`zone.observability.tracing.settings.update.enabled`; boolean, optional) — Whether Cloudflare Traces is enabled for the zone.
- `forward_context` (`zone.observability.tracing.settings.update.forward_context`; boolean, optional) — Whether trace context is sent externally or across a zone boundary.
- `persist` (`zone.observability.tracing.settings.update.persist`; boolean, optional) — Whether traces are persisted in Cloudflare.
- `propagation_policy` (`zone.observability.tracing.settings.update.propagation_policy`; string, optional) — When inbound trace context may be continued. Authenticated propagation is not supported yet.
  - one of `"accept"`, `"authenticated"`, `"reject"`
- `sampling_ratio` (`zone.observability.tracing.settings.update.sampling_ratio`; number, optional) — The ratio of requests sampled for tracing, from 0 to 1.
  - maximum: `1` · minimum: `0`

## Example request

```json
{
  "destinations": [
    "string"
  ],
  "enabled": true,
  "forward_context": true,
  "persist": true,
  "propagation_policy": "accept",
  "sampling_ratio": 1
}
```

## Code samples

### cf CLI

```cf
cf o11y tracing settings update
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/observability/tracing/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const setting = await client.zones.observability.tracing.settings.update({ zone_id: 'zone_id' });

console.log(setting.destinations);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
setting = client.zones.observability.tracing.settings.update(
    zone_id="zone_id",
)
print(setting.destinations)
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
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  setting, err := client.Zones.Observability.Tracing.Settings.Update(context.TODO(), zones.ObservabilityTracingSettingUpdateParams{
    ZoneID: cloudflare.F("zone_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", setting.Destinations)
}

```

### Terraform

```terraform
resource "cloudflare_zone_tracing" "example_zone_tracing" {
  zone_id = "zone_id"
  destinations = ["x"]
  enabled = true
  forward_context = true
  persist = true
  propagation_policy = "accept"
  sampling_ratio = 0
}

# Import an existing cloudflare_zone_tracing:
# terraform import cloudflare_zone_tracing.example '<zone_id>'
```

## Responses

### 200

Successful request

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "Successful request"
    }
  ],
  "result": {
    "destinations": [
      "string"
    ],
    "enabled": true,
    "forward_context": true,
    "persist": true,
    "propagation_policy": "accept",
    "sampling_ratio": 1
  },
  "success": true
}
```

- `errors` (`zone.observability.tracing.settings.update.response.200.errors`; array of object, required)
  - `message` (`zone.observability.tracing.settings.update.response.200.errors.message`; string, required)
- `messages` (`zone.observability.tracing.settings.update.response.200.messages`; array of object, required)
  - `message` (`zone.observability.tracing.settings.update.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`zone.observability.tracing.settings.update.response.200.result`; object, required)
  - `destinations` (`zone.observability.tracing.settings.update.response.200.result.destinations`; array of string, required) — Up to 100 OpenTelemetry destination identifiers that receive traces.
    - maxLength: `256` · minLength: `1`
  - `enabled` (`zone.observability.tracing.settings.update.response.200.result.enabled`; boolean, required) — Whether Cloudflare Traces is enabled for the zone.
  - `forward_context` (`zone.observability.tracing.settings.update.response.200.result.forward_context`; boolean, required) — Whether trace context is sent externally or across a zone boundary.
  - `persist` (`zone.observability.tracing.settings.update.response.200.result.persist`; boolean, required) — Whether traces are persisted in Cloudflare.
  - `propagation_policy` (`zone.observability.tracing.settings.update.response.200.result.propagation_policy`; string, required) — When inbound trace context may be continued. Authenticated propagation is not supported yet.
    - one of `"accept"`, `"authenticated"`, `"reject"`
  - `sampling_ratio` (`zone.observability.tracing.settings.update.response.200.result.sampling_ratio`; number, required) — The ratio of requests sampled for tracing, from 0 to 1.
    - maximum: `1` · minimum: `0`
- `success` (`zone.observability.tracing.settings.update.response.200.success`; boolean, required)
  - one of `true`

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Bad Request"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`zone.observability.tracing.settings.update.response.400.errors`; array of object, required)
  - `message` (`zone.observability.tracing.settings.update.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`zone.observability.tracing.settings.update.response.400.errors.detail`; string, optional)
- `messages` (`zone.observability.tracing.settings.update.response.400.messages`; array of object, required)
  - `message` (`zone.observability.tracing.settings.update.response.400.messages.message`; string, required)
- `success` (`zone.observability.tracing.settings.update.response.400.success`; boolean, required)
  - one of `false`

### 401

Unauthorized

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Unauthorized"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`zone.observability.tracing.settings.update.response.401.errors`; array of object, required)
  - `message` (`zone.observability.tracing.settings.update.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`zone.observability.tracing.settings.update.response.401.errors.detail`; string, optional)
- `messages` (`zone.observability.tracing.settings.update.response.401.messages`; array of object, required)
  - `message` (`zone.observability.tracing.settings.update.response.401.messages.message`; string, required)
- `success` (`zone.observability.tracing.settings.update.response.401.success`; boolean, required)
  - one of `false`

### 403

Forbidden

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Forbidden"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`zone.observability.tracing.settings.update.response.403.errors`; array of object, required)
  - `message` (`zone.observability.tracing.settings.update.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`zone.observability.tracing.settings.update.response.403.errors.detail`; string, optional)
- `messages` (`zone.observability.tracing.settings.update.response.403.messages`; array of object, required)
  - `message` (`zone.observability.tracing.settings.update.response.403.messages.message`; string, required)
- `success` (`zone.observability.tracing.settings.update.response.403.success`; boolean, required)
  - one of `false`

### 500

Internal error

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Internal error"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`zone.observability.tracing.settings.update.response.500.errors`; array of object, required)
  - `message` (`zone.observability.tracing.settings.update.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`zone.observability.tracing.settings.update.response.500.errors.detail`; string, optional)
- `messages` (`zone.observability.tracing.settings.update.response.500.messages`; array of object, required)
  - `message` (`zone.observability.tracing.settings.update.response.500.messages.message`; string, required)
- `success` (`zone.observability.tracing.settings.update.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/tracing/settings/methods/update/index.md
