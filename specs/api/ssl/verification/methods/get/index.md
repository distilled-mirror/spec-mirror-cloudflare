---
title: "SSL Verification Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# SSL Verification Details

Path: API Reference › SSL › Verification

`GET /zones/{zone_id}/ssl/verification`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/ssl/verification`

Get SSL Verification Info for a Zone.

Accepted token permissions (at least one required): `Access: Mutual TLS Certificates Write`, `Access: Mutual TLS Certificates Read`, `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`ssl-verification-ssl-verification-details.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `retry` (`ssl-verification-ssl-verification-details.query.retry`; boolean, optional) — Immediately retry SSL Verification.
  - one of `true` · example: `true`

## Code samples

### cf CLI

```cf
cf ssl verification get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/ssl/verification \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const verifications = await client.ssl.verification.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(verifications);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
verifications = client.ssl.verification.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(verifications)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/ssl"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  verifications, err := client.SSL.Verification.Get(context.TODO(), ssl.VerificationGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", verifications)
}

```

## Responses

### 200

SSL Verification Details response.

#### Example

```json
{
  "result": [
    {
      "brand_check": false,
      "cert_pack_uuid": "a77f8bd7-3b47-46b4-a6f1-75cf98109948",
      "certificate_status": "active",
      "signature": "ECDSAWithSHA256",
      "validation_method": "txt",
      "verification_info": {
        "record_name": "b3b90cfedd89a3e487d3e383c56c4267.example.com",
        "record_target": "6979be7e4cfc9e5c603e31df7efac9cc60fee82d.comodoca.com"
      },
      "verification_status": true,
      "verification_type": "cname"
    }
  ]
}
```

- `result` (`ssl-verification-ssl-verification-details.response.200.result`; array of object, optional)
  - `certificate_status` (`ssl-verification-ssl-verification-details.response.200.result.certificate_status`; string, required) — Current status of certificate.
    - one of `"initializing"`, `"authorizing"`, `"active"`, `"expired"`, `"issuing"`, `"timing_out"`, `"pending_deployment"` · example: `"active"`
  - `brand_check` (`ssl-verification-ssl-verification-details.response.200.result.brand_check`; boolean, optional) — Certificate Authority is manually reviewing the order.
    - example: `false`
  - `cert_pack_uuid` (`ssl-verification-ssl-verification-details.response.200.result.cert_pack_uuid`; string, optional) — Certificate Pack UUID.
    - example: `"a77f8bd7-3b47-46b4-a6f1-75cf98109948"`
  - `signature` (`ssl-verification-ssl-verification-details.response.200.result.signature`; string, optional) — Certificate's signature algorithm.
    - one of `"ECDSAWithSHA256"`, `"SHA1WithRSA"`, `"SHA256WithRSA"`
  - `validation_method` (`ssl-verification-ssl-verification-details.response.200.result.validation_method`; string, optional) — Validation method in use for a certificate pack order.
    - one of `"http"`, `"cname"`, `"txt"` · example: `"txt"`
  - `verification_info` (`ssl-verification-ssl-verification-details.response.200.result.verification_info`; object, optional) — Certificate's required verification information.
    - `record_name` (`ssl-verification-ssl-verification-details.response.200.result.verification_info.record_name`; string, optional) — Name of CNAME record.
      - one of `"record_name"`, `"http_url"`, `"cname"`, `"txt_name"` · format: `hostname` · example: `"b3b90cfedd89a3e487d3e383c56c4267.example.com"`
    - `record_target` (`ssl-verification-ssl-verification-details.response.200.result.verification_info.record_target`; string, optional) — Target of CNAME record.
      - one of `"record_value"`, `"http_body"`, `"cname_target"`, `"txt_value"` · format: `hostname` · example: `"6979be7e4cfc9e5c603e31df7efac9cc60fee82d.comodoca.com"`
  - `verification_status` (`ssl-verification-ssl-verification-details.response.200.result.verification_status`; boolean, optional) — Status of the required verification information, omitted if verification status is unknown.
    - example: `true`
  - `verification_type` (`ssl-verification-ssl-verification-details.response.200.result.verification_type`; string, optional) — Method of verification.
    - one of `"cname"`, `"meta tag"` · example: `"cname"`

### 4XX

SSL Verification Details response failure.

#### Example

```json
{
  "result": null,
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": false
}
```

- `result` (`ssl-verification-ssl-verification-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `errors` (`ssl-verification-ssl-verification-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ssl-verification-ssl-verification-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`ssl-verification-ssl-verification-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/verification/methods/get/index.md
