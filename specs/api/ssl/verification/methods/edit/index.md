---
title: "Update SSL Certificate Pack Validation Method"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update SSL Certificate Pack Validation Method

Path: API Reference › SSL › Verification

`PATCH /zones/{zone_id}/ssl/verification/{certificate_pack_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/ssl/verification/{certificate_pack_id}`

Update the configured SSL validation method for a Universal SSL certificate pack, or request another validation attempt for a pack in pending_validation. This endpoint does not change the validation method for advanced certificates.
For an active certificate pack, a method-only update saves the method without rerunning validation or replacing the active certificate. For a pack pending validation, changing the method initializes validation using the requested method. Cloudflare may select a different method during automatic renewal.
Omit validation_method, send an empty JSON object, or omit the request body to use the current or default method. For a pack in pending_validation, keeping the current method requests another validation attempt. Cloudflare may queue this attempt rather than complete validation before returning. For an active pack, an empty JSON object or a request without a body does not rerun DCV. The response returns the current status and does not guarantee that validation has completed.
Available methods depend on the DNS setup and certificate authority. For Google Trust Services, Let's Encrypt, and SSL.com, full DNS setups support txt only, while partial DNS setups support txt or http. HTTP validation does not support wildcard certificates. This endpoint allows four PATCH requests per zone per 60 seconds.

Accepted token permissions (at least one required): `Access: Mutual TLS Certificates Write`, `Access: Mutual TLS Certificates Read`, `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `certificate_pack_id` (`ssl-verification-edit-ssl-certificate-pack-validation-method.path.certificate_pack_id`; string, required) — Certificate Pack UUID.
  - example: `"a77f8bd7-3b47-46b4-a6f1-75cf98109948"`
- `zone_id` (`ssl-verification-edit-ssl-certificate-pack-validation-method.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `validation_method` (`ssl-verification-edit-ssl-certificate-pack-validation-method.validation_method`; string, optional) — SSL validation method.
  - one of `"http"`, `"cname"`, `"txt"`, `"email"` · example: `"txt"`

## Example request

```json
{
  "validation_method": "txt"
}
```

## Code samples

### cf CLI

```cf
cf ssl verification edit <certificate-pack-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/ssl/verification/$CERTIFICATE_PACK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"validation_method":"txt"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.ssl.verification.edit('a77f8bd7-3b47-46b4-a6f1-75cf98109948', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.validation_method);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ssl.verification.edit(
    certificate_pack_id="a77f8bd7-3b47-46b4-a6f1-75cf98109948",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.validation_method)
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
  response, err := client.SSL.Verification.Edit(
    context.TODO(),
    "a77f8bd7-3b47-46b4-a6f1-75cf98109948",
    ssl.VerificationEditParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ValidationMethod)
}

```

## Responses

### 200

Update SSL Certificate Pack Validation Method response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "status": "pending_validation",
    "validation_method": "txt"
  }
}
```

- `errors` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.errors.message`; string, required)
  - `documentation_url` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.errors.documentation_url`; string, optional)
  - `source` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.errors.source`; object, optional)
    - `pointer` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.errors.source.pointer`; string, optional)
- `messages` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.messages.message`; string, required)
  - `documentation_url` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.messages.documentation_url`; string, optional)
  - `source` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.messages.source`; object, optional)
    - `pointer` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.messages.source.pointer`; string, optional)
- `success` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.result`; object, optional)
  - `status` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.result.status`; string, optional) — Result status.
    - example: `"pending_validation"`
  - `validation_method` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.200.result.validation_method`; string, optional) — SSL validation method.
    - one of `"http"`, `"cname"`, `"txt"`, `"email"` · example: `"txt"`

### 4XX

Update SSL Certificate Pack Validation Method response failure.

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

- `errors` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ssl-verification-edit-ssl-certificate-pack-validation-method.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/verification/methods/edit/index.md
