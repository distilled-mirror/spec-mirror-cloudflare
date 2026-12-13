---
title: "Get a filter"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a filter

> **Deprecated.**

Path: API Reference › Firewall › Filters

`GET /zones/{zone_id}/filters/{filter_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/filters/{filter_id}`

Fetches the details of a filter.

Accepted token permissions (at least one required): `Firewall Services Write`, `Firewall Services Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `filter_id` (`filters-get-a-filter.path.filter_id`; string, required) — The unique identifier of the filter.
  - maxLength: `32` · minLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b61"`
- `zone_id` (`filters-get-a-filter.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/filters/$FILTER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const firewallFilter = await client.filters.get('372e67954025e0ba6aaa6d586b9e0b61', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(firewallFilter.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
firewall_filter = client.filters.get(
    filter_id="372e67954025e0ba6aaa6d586b9e0b61",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(firewall_filter.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/filters"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  firewallFilter, err := client.Filters.Get(
    context.TODO(),
    "372e67954025e0ba6aaa6d586b9e0b61",
    filters.FilterGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", firewallFilter.ID)
}

```

### Terraform

```terraform
resource "cloudflare_filter" "example_filter" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  body = [{
    description = "Restrict access from these browsers on this address range."
    expression = "(http.request.uri.path ~ \".*wp-login.php\" or http.request.uri.path ~ \".*xmlrpc.php\") and ip.addr ne 172.16.22.155"
    paused = false
    ref = "FIL-100"
  }]
}

# Import an existing cloudflare_filter:
# terraform import cloudflare_filter.example '<zone_id>/<filter_id>'

data "cloudflare_filter" "example_filter" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  filter_id = "372e67954025e0ba6aaa6d586b9e0b61"
}
```

## Responses

### 200

Get a filter response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "description": "Restrict access from these browsers on this address range.",
    "expression": "(http.request.uri.path ~ \".*wp-login.php\" or http.request.uri.path ~ \".*xmlrpc.php\") and ip.addr ne 172.16.22.155",
    "id": "372e67954025e0ba6aaa6d586b9e0b61",
    "paused": false,
    "ref": "FIL-100"
  },
  "success": true
}
```

- `errors` (`filters-get-a-filter.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`filters-get-a-filter.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`filters-get-a-filter.response.200.errors.message`; string, required)
- `messages` (`filters-get-a-filter.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`filters-get-a-filter.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`filters-get-a-filter.response.200.messages.message`; string, required)
- `result` (`filters-get-a-filter.response.200.result`; object, required)
  - `description` (`filters-get-a-filter.response.200.result.description`; string, optional) — An informative summary of the filter.
    - maxLength: `500` · example: `"Restrict access from these browsers on this address range."`
  - `expression` (`filters-get-a-filter.response.200.result.expression`; string, optional) — The filter expression. For more information, refer to [Expressions](https://developers.cloudflare.com/ruleset-engine/rules-language/expressions/).
    - example: `"(http.request.uri.path ~ \".*wp-login.php\" or http.request.uri.path ~ \".*xmlrpc.php\") and ip.addr ne 172.16.22.155"`
  - `id` (`filters-get-a-filter.response.200.result.id`; string, optional) — The unique identifier of the filter.
    - maxLength: `32` · minLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b61"`
  - `paused` (`filters-get-a-filter.response.200.result.paused`; boolean, optional) — When true, indicates that the filter is currently paused.
    - example: `false`
  - `ref` (`filters-get-a-filter.response.200.result.ref`; string, optional) — A short reference tag. Allows you to select related filters.
    - maxLength: `50` · example: `"FIL-100"`
- `success` (`filters-get-a-filter.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get a filter response failure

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

- `errors` (`filters-get-a-filter.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`filters-get-a-filter.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`filters-get-a-filter.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`filters-get-a-filter.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/filters/methods/get/index.md
