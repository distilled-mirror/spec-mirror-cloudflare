---
title: "Update CT Alerting Subscription"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update CT Alerting Subscription

Path: API Reference › SSL › CT Alerting

`PATCH /zones/{zone_id}/ct/alerting`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/ct/alerting`

Create or update the Certificate Transparency alerting subscription for a zone. Enables or disables email notifications when certificates are issued for the zone's domains.
The `enabled` field is required on every request and controls whether the subscription is active. The `emails` field is optional and, when provided, replaces the stored recipient list for the zone. When `emails` is omitted, the stored recipient list is preserved and only the enabled state is toggled. A maximum of 100 email addresses may be configured per zone.
Requests that omit `enabled` are rejected with error code 1008.
Subscribe and unsubscribe notification emails are only sent for recipients whose effective subscription state changes. Idempotent requests (no state change) send no notification email.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`ct-alerting-update-subscription.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `enabled` (`ct-alerting-update-subscription.enabled`; boolean, required) — Whether CT alerting is enabled for the zone.
  - example: `true`
- `emails` (`ct-alerting-update-subscription.emails`; array of string, optional) — Email addresses that receive CT alert notifications for the zone. A maximum of 100 addresses may be configured. Each address must be a valid RFC 5322 email address and must not contain a comma. Omitted from responses when no addresses are configured.
  - format: `email` · example: `["security@example.com","admin@example.com"]`

## Example request

```json
{
  "emails": [
    "security@example.com",
    "admin@example.com"
  ],
  "enabled": true
}
```

## Code samples

### cf CLI

```cf
cf ssl ct-alerting update \
    --enabled
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/ct/alerting \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const ctAlertingSubscription = await client.zones.ct.alerting.edit({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  enabled: true,
});

console.log(ctAlertingSubscription.enabled);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
ct_alerting_subscription = client.zones.ct.alerting.edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    enabled=True,
)
print(ct_alerting_subscription.enabled)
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
  ctAlertingSubscription, err := client.Zones.CT.Alerting.Edit(context.TODO(), zones.CTAlertingEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Enabled: cloudflare.F(true),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ctAlertingSubscription.Enabled)
}

```

### Terraform

```terraform
resource "cloudflare_ct_alerting" "example_ct_alerting" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  enabled = true
  emails = ["security@example.com", "admin@example.com"]
}

# Import an existing cloudflare_ct_alerting:
# terraform import cloudflare_ct_alerting.example '<zone_id>'
```

## Responses

### 200

Update CT Alerting Subscription response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "emails": [
      "security@example.com",
      "admin@example.com"
    ],
    "enabled": true
  }
}
```

- `errors` (`ct-alerting-update-subscription.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ct-alerting-update-subscription.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ct-alerting-update-subscription.response.200.errors.message`; string, required)
  - `documentation_url` (`ct-alerting-update-subscription.response.200.errors.documentation_url`; string, optional)
  - `source` (`ct-alerting-update-subscription.response.200.errors.source`; object, optional)
    - `pointer` (`ct-alerting-update-subscription.response.200.errors.source.pointer`; string, optional)
- `messages` (`ct-alerting-update-subscription.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ct-alerting-update-subscription.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ct-alerting-update-subscription.response.200.messages.message`; string, required)
  - `documentation_url` (`ct-alerting-update-subscription.response.200.messages.documentation_url`; string, optional)
  - `source` (`ct-alerting-update-subscription.response.200.messages.source`; object, optional)
    - `pointer` (`ct-alerting-update-subscription.response.200.messages.source.pointer`; string, optional)
- `success` (`ct-alerting-update-subscription.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`ct-alerting-update-subscription.response.200.result`; object, optional) — Certificate Transparency alerting subscription settings for a zone.
  - `enabled` (`ct-alerting-update-subscription.response.200.result.enabled`; boolean, required) — Whether CT alerting is enabled for the zone.
    - example: `true`
  - `emails` (`ct-alerting-update-subscription.response.200.result.emails`; array of string, optional) — Email addresses that receive CT alert notifications for the zone. A maximum of 100 addresses may be configured. Each address must be a valid RFC 5322 email address and must not contain a comma. Omitted from responses when no addresses are configured.
    - format: `email` · example: `["security@example.com","admin@example.com"]`

### 4XX

Update CT Alerting Subscription response failure.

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
  "success": false,
  "result": null
}
```

- `errors` (`ct-alerting-update-subscription.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ct-alerting-update-subscription.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`ct-alerting-update-subscription.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`ct-alerting-update-subscription.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/ct-alerting/methods/update/index.md
