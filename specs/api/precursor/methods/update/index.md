---
title: "Update Zone Precursor Config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Zone Precursor Config

Path: API Reference › Precursor

`PUT /zones/{zone_id}/precursor`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/precursor`

Updates the Precursor configuration for a zone.

`mode` controls whether Precursor detection is off, monitoring, or
armed. `show_interstitial` controls the zone-level response when armed.
`rules` is the ordered list of overrides for matching requests.

This is a partial update: only the fields present in the request body
are changed.

- Sending an empty array (`[]`) clears all rules.
- At least one of `mode`, `show_interstitial`, or `rules` must be
  present; an empty body (`{}`) is rejected with `400`.
- Rule `id` is read-only (assigned by Cloudflare) and ignored on input.
- Rule `show_interstitial` is required and controls the response for
  requests that match that rule.
- Rule `expression` is limited to 4000 characters. The limit applies to
  each rule individually, not to the combined size of all rules.

Accepted token permissions (at least one required): `Precursor Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`precursor-for-a-zone-update-config.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `Cloudflare-Version` (`precursor-for-a-zone-update-config.header.Cloudflare-Version`; string, required) — Selects the split Precursor API schema.
  - one of `"1.0"` · default: `"1.0"`

## Request body

_Required._

- `mode` (`precursor-for-a-zone-update-config.mode`; string, optional) — Controls Precursor detection for the zone. `off` disables detection, `monitor` records detections without affecting bot scores, and `arm` allows detections to affect bot scores.
  - one of `"off"`, `"monitor"`, `"arm"` · default: `"off"` · example: `"off"`
- `rules` (`precursor-for-a-zone-update-config.rules`; array of object, optional) — The ordered list of Precursor rules for the zone.
  - `expression` (`precursor-for-a-zone-update-config.rules.expression`; string, required) — The filter expression that determines which requests the rule matches.
    - maxLength: `4000` · example: `"http.request.uri.path eq \"/login\""`
  - `show_interstitial` (`precursor-for-a-zone-update-config.rules.show_interstitial`; boolean, required) — Whether Precursor shows an interstitial when it takes action on a request.
    - example: `true`
  - `description` (`precursor-for-a-zone-update-config.rules.description`; string, optional) — An informative description of the rule.
    - default: `""` · example: `"Show an interstitial on the login path"`
  - `enabled` (`precursor-for-a-zone-update-config.rules.enabled`; boolean, optional) — Whether the rule is active.
    - default: `true` · example: `true`
- `show_interstitial` (`precursor-for-a-zone-update-config.show_interstitial`; boolean, optional) — Whether Precursor shows an interstitial when it takes action on a request.
  - example: `true`

## Example requests

### Monitor detections without affecting bot scores

```json
{
  "mode": "monitor"
}
```

### Disable precursor for the zone

```json
{
  "mode": "off"
}
```

### Replace rules while leaving zone-level settings unchanged

```json
{
  "rules": [
    {
      "description": "Show an interstitial on the login path",
      "enabled": true,
      "expression": "http.request.uri.path eq \"/login\"",
      "show_interstitial": true
    }
  ]
}
```

### Arm detection and configure an interstitial override

```json
{
  "mode": "arm",
  "rules": [
    {
      "description": "Show an interstitial on the login path",
      "enabled": true,
      "expression": "http.request.uri.path eq \"/login\"",
      "show_interstitial": true
    }
  ],
  "show_interstitial": false
}
```

## Code samples

### cf CLI

```cf
cf precursor update \
    --cloudflare-version <cloudflare-version>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/precursor \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H "Cloudflare-Version: $CLOUDFLARE_VERSION" \
    -H 'Content-Type: application/json' \
    -d '{"mode":"monitor"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const precursorConfig = await client.precursor.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  mode: 'monitor',
});

console.log(precursorConfig.mode);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
precursor_config = client.precursor.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    mode="monitor",
)
print(precursor_config.mode)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/precursor"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  precursorConfig, err := client.Precursor.Update(context.TODO(), precursor.PrecursorUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    PrecursorConfig: precursor.PrecursorConfigParam{

    },
    CloudflareVersion: cloudflare.F(precursor.PrecursorUpdateParamsCloudflareVersion1_0),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", precursorConfig.Mode)
}

```

### Terraform

```terraform
resource "cloudflare_precursor" "example_precursor" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  mode = "monitor"
  rules = [{
    expression = "http.request.uri.path eq \"/login\""
    show_interstitial = true
    description = "Show an interstitial on the login path"
    enabled = true
  }]
  show_interstitial = true
}

# Import an existing cloudflare_precursor:
# terraform import cloudflare_precursor.example '<zone_id>/<cloudflare_version>'
```

## Responses

### 200

Update Precursor response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "mode": "arm",
    "rules": [
      {
        "description": "Show an interstitial on the shop page",
        "enabled": true,
        "expression": "http.request.uri.path eq \"/shop\"",
        "show_interstitial": true
      }
    ],
    "show_interstitial": false
  }
}
```

- `errors` (`precursor-for-a-zone-update-config.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`precursor-for-a-zone-update-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`precursor-for-a-zone-update-config.response.200.errors.message`; string, required)
  - `documentation_url` (`precursor-for-a-zone-update-config.response.200.errors.documentation_url`; string, optional)
  - `source` (`precursor-for-a-zone-update-config.response.200.errors.source`; object, optional)
    - `pointer` (`precursor-for-a-zone-update-config.response.200.errors.source.pointer`; string, optional)
- `messages` (`precursor-for-a-zone-update-config.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`precursor-for-a-zone-update-config.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`precursor-for-a-zone-update-config.response.200.messages.message`; string, required)
  - `documentation_url` (`precursor-for-a-zone-update-config.response.200.messages.documentation_url`; string, optional)
  - `source` (`precursor-for-a-zone-update-config.response.200.messages.source`; object, optional)
    - `pointer` (`precursor-for-a-zone-update-config.response.200.messages.source.pointer`; string, optional)
- `success` (`precursor-for-a-zone-update-config.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`precursor-for-a-zone-update-config.response.200.result`; object, optional)
  - example: `{"mode":"arm","rules":[{"description":"Show an interstitial on the shop page","enabled":true,"expression":"http.request.uri.path eq \"/shop\"","show_interstitial":true}],"show_interstitial":false}`
  - `mode` (`precursor-for-a-zone-update-config.response.200.result.mode`; string, optional) — Controls Precursor detection for the zone. `off` disables detection, `monitor` records detections without affecting bot scores, and `arm` allows detections to affect bot scores.
    - one of `"off"`, `"monitor"`, `"arm"` · default: `"off"` · example: `"off"`
  - `rules` (`precursor-for-a-zone-update-config.response.200.result.rules`; array of object, optional) — The ordered list of Precursor rules for the zone.
    - `expression` (`precursor-for-a-zone-update-config.response.200.result.rules.expression`; string, required) — The filter expression that determines which requests the rule matches.
      - maxLength: `4000` · example: `"http.request.uri.path eq \"/login\""`
    - `show_interstitial` (`precursor-for-a-zone-update-config.response.200.result.rules.show_interstitial`; boolean, required) — Whether Precursor shows an interstitial when it takes action on a request.
      - example: `true`
    - `description` (`precursor-for-a-zone-update-config.response.200.result.rules.description`; string, optional) — An informative description of the rule.
      - default: `""` · example: `"Show an interstitial on the login path"`
    - `enabled` (`precursor-for-a-zone-update-config.response.200.result.rules.enabled`; boolean, optional) — Whether the rule is active.
      - default: `true` · example: `true`
    - `id` (`precursor-for-a-zone-update-config.response.200.result.rules.id`; string, optional) — The read-only identifier that Cloudflare assigns to the rule.
      - example: `"3a03d665bac043e3a684e0d385a4b1e2"`
  - `show_interstitial` (`precursor-for-a-zone-update-config.response.200.result.show_interstitial`; boolean, optional) — Whether Precursor shows an interstitial when it takes action on a request.
    - example: `true`

### 4XX

Update Precursor response failure.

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

- `errors` (`precursor-for-a-zone-update-config.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`precursor-for-a-zone-update-config.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`precursor-for-a-zone-update-config.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`precursor-for-a-zone-update-config.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/precursor/methods/update/index.md
