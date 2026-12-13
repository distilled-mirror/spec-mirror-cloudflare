---
title: "Delete Custom Origin Trust Store"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Custom Origin Trust Store

Path: API Reference › ACM › Custom Trust Store

`DELETE /zones/{zone_id}/acm/custom_trust_store/{custom_origin_trust_store_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/acm/custom_trust_store/{custom_origin_trust_store_id}`

Removes a root CA certificate from the custom origin trust store. Origins using certificates signed by this CA will no longer be trusted.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `custom_origin_trust_store_id` (`custom-origin-trust-store-delete.path.custom_origin_trust_store_id`; string, required) — Certificate identifier tag.
  - maxLength: `36` · example: `"2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"`
- `zone_id` (`custom-origin-trust-store-delete.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf acm custom-trust-store delete <custom-origin-trust-store-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/acm/custom_trust_store/$CUSTOM_ORIGIN_TRUST_STORE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customTrustStore = await client.acm.customTrustStore.delete(
  '2458ce5a-0c35-4c7f-82c7-8e9487d3ff60',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(customTrustStore.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_trust_store = client.acm.custom_trust_store.delete(
    custom_origin_trust_store_id="2458ce5a-0c35-4c7f-82c7-8e9487d3ff60",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(custom_trust_store.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/acm"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  customTrustStore, err := client.ACM.CustomTrustStore.Delete(
    context.TODO(),
    "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60",
    acm.CustomTrustStoreDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customTrustStore.ID)
}

```

### Terraform

```terraform
resource "cloudflare_custom_origin_trust_store" "example_custom_origin_trust_store" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  certificate = <<EOT
  -----BEGIN CERTIFICATE-----
  MIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...
  -----END CERTIFICATE-----

  EOT
}

# Import an existing cloudflare_custom_origin_trust_store:
# terraform import cloudflare_custom_origin_trust_store.example '<zone_id>/<custom_origin_trust_store_id>'
```

## Responses

### 200

Delete Custom Origin Trust Store response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"
  }
}
```

- `errors` (`custom-origin-trust-store-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-origin-trust-store-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-origin-trust-store-delete.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-origin-trust-store-delete.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-origin-trust-store-delete.response.200.errors.source`; object, optional)
    - `pointer` (`custom-origin-trust-store-delete.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-origin-trust-store-delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-origin-trust-store-delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-origin-trust-store-delete.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-origin-trust-store-delete.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-origin-trust-store-delete.response.200.messages.source`; object, optional)
    - `pointer` (`custom-origin-trust-store-delete.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-origin-trust-store-delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-origin-trust-store-delete.response.200.result`; object, optional)
  - `id` (`custom-origin-trust-store-delete.response.200.result.id`; string, optional) — Certificate identifier tag.
    - maxLength: `36` · example: `"2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"`

### 4XX

Delete Custom Origin Trust Store response failure.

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

- `errors` (`custom-origin-trust-store-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-origin-trust-store-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`custom-origin-trust-store-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`custom-origin-trust-store-delete.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/acm/custom-trust-store/methods/delete/index.md
