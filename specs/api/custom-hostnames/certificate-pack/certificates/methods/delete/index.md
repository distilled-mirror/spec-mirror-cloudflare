---
title: "Delete Single Certificate And Key For Custom Hostname"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Single Certificate And Key For Custom Hostname

Path: API Reference › Custom Hostnames › Certificate Pack › Certificates

`DELETE /zones/{zone_id}/custom_hostnames/{custom_hostname_id}/certificate_pack/{certificate_pack_id}/certificates/{certificate_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/custom_hostnames/{custom_hostname_id}/certificate_pack/{certificate_pack_id}/certificates/{certificate_id}`

Delete a single custom certificate from a certificate pack that contains two bundled certificates. Deletion is subject to the following constraints. You cannot delete a certificate if it is the only remaining certificate in the pack. At least one certificate must remain in the pack.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `custom_hostname_id` (`custom-hostname-for-a-zone-delete_single_certificate_and_key_in_a_custom_hostname.path.custom_hostname_id`; string, required) — Custom hostname identifier tag.
  - maxLength: `36` · minLength: `36` · example: `"0d89c70d-ad9f-4843-b99f-6cc0252067e9"`
- `certificate_pack_id` (`custom-hostname-for-a-zone-delete_single_certificate_and_key_in_a_custom_hostname.path.certificate_pack_id`; string, required) — Custom hostname identifier tag.
  - maxLength: `36` · minLength: `36` · example: `"0d89c70d-ad9f-4843-b99f-6cc0252067e9"`
- `certificate_id` (`custom-hostname-for-a-zone-delete_single_certificate_and_key_in_a_custom_hostname.path.certificate_id`; string, required) — Custom hostname identifier tag.
  - maxLength: `36` · minLength: `36` · example: `"0d89c70d-ad9f-4843-b99f-6cc0252067e9"`
- `zone_id` (`custom-hostname-for-a-zone-delete_single_certificate_and_key_in_a_custom_hostname.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf custom-hostnames certificate-pack certificates delete <certificate-id> \
    --custom-hostname-id <custom-hostname-id> \
    --certificate-pack-id <certificate-pack-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/custom_hostnames/$CUSTOM_HOSTNAME_ID/certificate_pack/$CERTIFICATE_PACK_ID/certificates/$CERTIFICATE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const certificate = await client.customHostnames.certificatePack.certificates.delete(
  '0d89c70d-ad9f-4843-b99f-6cc0252067e9',
  {
    zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
    custom_hostname_id: '0d89c70d-ad9f-4843-b99f-6cc0252067e9',
    certificate_pack_id: '0d89c70d-ad9f-4843-b99f-6cc0252067e9',
  },
);

console.log(certificate.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
certificate = client.custom_hostnames.certificate_pack.certificates.delete(
    certificate_id="0d89c70d-ad9f-4843-b99f-6cc0252067e9",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    custom_hostname_id="0d89c70d-ad9f-4843-b99f-6cc0252067e9",
    certificate_pack_id="0d89c70d-ad9f-4843-b99f-6cc0252067e9",
)
print(certificate.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/custom_hostnames"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  certificate, err := client.CustomHostnames.CertificatePack.Certificates.Delete(
    context.TODO(),
    "0d89c70d-ad9f-4843-b99f-6cc0252067e9",
    "0d89c70d-ad9f-4843-b99f-6cc0252067e9",
    "0d89c70d-ad9f-4843-b99f-6cc0252067e9",
    custom_hostnames.CertificatePackCertificateDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", certificate.ID)
}

```

## Responses

### 202

Delete Single Certificate and Key In a Custom Hostname response.

#### Example

```json
{
  "id": "0d89c70d-ad9f-4843-b99f-6cc0252067e9"
}
```

- `id` (`custom-hostname-for-a-zone-delete_single_certificate_and_key_in_a_custom_hostname.response.202.id`; string, optional) — Custom hostname identifier tag.
  - maxLength: `36` · minLength: `36` · example: `"0d89c70d-ad9f-4843-b99f-6cc0252067e9"`

### 4XX

Delete Single Certificate and Key In a Custom Hostname response failure.

#### Example

```json
{
  "id": "0d89c70d-ad9f-4843-b99f-6cc0252067e9",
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

- `errors` (`custom-hostname-for-a-zone-delete_single_certificate_and_key_in_a_custom_hostname.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-hostname-for-a-zone-delete_single_certificate_and_key_in_a_custom_hostname.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-hostname-for-a-zone-delete_single_certificate_and_key_in_a_custom_hostname.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-hostname-for-a-zone-delete_single_certificate_and_key_in_a_custom_hostname.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `id` (`custom-hostname-for-a-zone-delete_single_certificate_and_key_in_a_custom_hostname.response.4XX.id`; string, optional) — Custom hostname identifier tag.
  - maxLength: `36` · minLength: `36` · example: `"0d89c70d-ad9f-4843-b99f-6cc0252067e9"`


Source: https://docs.cf-api-docs.workers.dev/api/custom-hostnames/certificate-pack/certificates/methods/delete/index.md
