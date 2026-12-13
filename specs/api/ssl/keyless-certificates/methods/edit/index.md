---
title: "Edit Keyless SSL Configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit Keyless SSL Configuration

Path: API Reference › SSL › Keyless Certificates

`PATCH /zones/{zone_id}/keyless_certificates/{keyless_certificate_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/keyless_certificates/{keyless_certificate_id}`

This will update attributes of a Keyless SSL. Consists of one or more of the following:  host,name,port.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `keyless_certificate_id` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.path.keyless_certificate_id`; string, required) — Keyless certificate identifier tag.
  - maxLength: `32` · example: `"4d2844d2ce78891c34d0b6c0535a291e"`
- `zone_id` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `enabled` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.enabled`; boolean, optional, deprecated) — Whether or not the Keyless SSL is on or off.
  - example: `false`
- `host` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.host`; string, optional) — The keyless SSL name.
  - format: `hostname` · maxLength: `253` · example: `"example.com"`
- `name` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.name`; string, optional) — The keyless SSL name.
  - maxLength: `180` · example: `"example.com Keyless SSL"`
- `port` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.port`; number, optional) — The keyless SSL port used to communicate between Cloudflare and the client's Keyless SSL server.
  - maxLength: `65535` · default: `24008` · example: `24008`
- `tunnel` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.tunnel`; object, optional) — Configuration for using Keyless SSL through a Cloudflare Tunnel.
  - `private_ip` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.tunnel.private_ip`; string, required) — Private IP of the Key Server Host.
    - example: `"10.0.0.1"`
  - `vnet_id` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.tunnel.vnet_id`; string, required) — Cloudflare Tunnel Virtual Network ID.
    - example: `"7365377a-85a4-4390-9480-531ef7dc7a3c"`

## Example request

```json
{
  "enabled": false,
  "host": "example.com",
  "name": "example.com Keyless SSL",
  "port": 24008,
  "tunnel": {
    "private_ip": "10.0.0.1",
    "vnet_id": "7365377a-85a4-4390-9480-531ef7dc7a3c"
  }
}
```

## Code samples

### cf CLI

```cf
cf ssl keyless-certificates edit <keyless-certificate-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/keyless_certificates/$KEYLESS_CERTIFICATE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":false,"host":"example.com","name":"example.com Keyless SSL","port":24008}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const keylessCertificate = await client.keylessCertificates.edit(
  '4d2844d2ce78891c34d0b6c0535a291e',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(keylessCertificate.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
keyless_certificate = client.keyless_certificates.edit(
    keyless_certificate_id="4d2844d2ce78891c34d0b6c0535a291e",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(keyless_certificate.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/keyless_certificates"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  keylessCertificate, err := client.KeylessCertificates.Edit(
    context.TODO(),
    "4d2844d2ce78891c34d0b6c0535a291e",
    keyless_certificates.KeylessCertificateEditParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", keylessCertificate.ID)
}

```

### Terraform

```terraform
resource "cloudflare_keyless_certificate" "example_keyless_certificate" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  certificate = <<EOT
  -----BEGIN CERTIFICATE-----
  MIIDtTCCAp2gAwIBAgIJAM15n7fdxhRtMA0GCSqGSIb3DQEBBQUAMEUxCzAJBgNV
  BAYTAlVTMRMwEQYDVQQIEwpTb21lLVN0YXRlMSEwHwYDVQQKExhJbnRlcm5ldCBX
  aWRnaXRzIFB0eSBMdGQwHhcNMTQwMzExMTkyMTU5WhcNMTQwNDEwMTkyMTU5WjBF
  MQswCQYDVQQGEwJVUzETMBEGA1UECBMKU29tZS1TdGF0ZTEhMB8GA1UEChMYSW50
  ZXJuZXQgV2lkZ2l0cyBQdHkgTHRkMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIB
  CgKCAQEAvq3sKsHpeduJHimOK+fvQdKsI8z8A05MZyyLp2/R/GE8FjNv+hkVY1WQ
  LIyTNNQH7CJecE1nbTfo8Y56S7x/rhxC6/DJ8MIulapFPnorq46KU6yRxiM0MQ3N
  nTJHlHA2ozZta6YBBfVfhHWl1F0IfNbXCLKvGwWWMbCx43OfW6KTkbRnE6gFWKuO
  fSO5h2u5TaWVuSIzBvYs7Vza6m+gtYAvKAJV2nSZ+eSEFPDo29corOy8+huEOUL8
  5FAw4BFPsr1TlrlGPFitduQUHGrSL7skk1ESGza0to3bOtrodKei2s9bk5MXm7lZ
  qI+WZJX4Zu9+mzZhc9pCVi8r/qlXuQIDAQABo4GnMIGkMB0GA1UdDgQWBBRvavf+
  sWM4IwKiH9X9w1vl6nUVRDB1BgNVHSMEbjBsgBRvavf+sWM4IwKiH9X9w1vl6nUV
  RKFJpEcwRTELMAkGA1UEBhMCVVMxEzARBgNVBAgTClNvbWUtU3RhdGUxITAfBgNV
  BAoTGEludGVybmV0IFdpZGdpdHMgUHR5IEx0ZIIJAM15n7fdxhRtMAwGA1UdEwQF
  MAMBAf8wDQYJKoZIhvcNAQEFBQADggEBABY2ZzBaW0dMsAAT7tPJzrVWVzQx6KU4
  UEBLudIlWPlkAwTnINCWR/8eNjCCmGA4heUdHmazdpPa8RzwOmc0NT1NQqzSyktt
  vTqb4iHD7+8f9MqJ9/FssCfTtqr/Qst/hGH4Wmdf1EJ/6FqYAAb5iRlPgshFZxU8
  uXtA8hWn6fK6eISD9HBdcAFToUvKNZ1BIDPvh9f95Ine8ar6yGd56TUNrHR8eHBs
  ESxz5ddVR/oWRysNJ+aGAyYqHS8S/ttmC7r4XCAHqXptkHPCGRqkAhsterYhd4I8
  /cBzejUobNCjjHFbtkAL/SjxZOLW+pNkZwfeYdM8iPkD54Uua1v2tdw=
  -----END CERTIFICATE-----
  EOT
  host = "example.com"
  port = 24008
  bundle_method = "ubiquitous"
  name = "example.com Keyless SSL"
  tunnel = {
    private_ip = "10.0.0.1"
    vnet_id = "7365377a-85a4-4390-9480-531ef7dc7a3c"
  }
}

# Import an existing cloudflare_keyless_certificate:
# terraform import cloudflare_keyless_certificate.example '<zone_id>/<keyless_certificate_id>'
```

## Responses

### 200

Edit Keyless SSL Configuration response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_on": "2014-01-01T05:20:00Z",
    "enabled": false,
    "host": "example.com",
    "id": "4d2844d2ce78891c34d0b6c0535a291e",
    "modified_on": "2014-01-01T05:20:00Z",
    "name": "example.com Keyless SSL",
    "permissions": [
      "#ssl:read",
      "#ssl:edit"
    ],
    "port": 24008,
    "status": "active",
    "tunnel": {
      "private_ip": "10.0.0.1",
      "vnet_id": "7365377a-85a4-4390-9480-531ef7dc7a3c"
    }
  }
}
```

- `errors` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.errors.message`; string, required)
  - `documentation_url` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.errors.documentation_url`; string, optional)
  - `source` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.errors.source`; object, optional)
    - `pointer` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.errors.source.pointer`; string, optional)
- `messages` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.messages.message`; string, required)
  - `documentation_url` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.messages.documentation_url`; string, optional)
  - `source` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.messages.source`; object, optional)
    - `pointer` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.messages.source.pointer`; string, optional)
- `success` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.result`; object, optional)
  - `created_on` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.result.created_on`; string, required) — When the Keyless SSL was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
  - `enabled` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.result.enabled`; boolean, required) — Whether or not the Keyless SSL is on or off.
    - example: `false`
  - `host` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.result.host`; string, required) — The keyless SSL name.
    - format: `hostname` · maxLength: `253` · example: `"example.com"`
  - `id` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.result.id`; string, required) — Keyless certificate identifier tag.
    - maxLength: `32` · example: `"4d2844d2ce78891c34d0b6c0535a291e"`
  - `modified_on` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.result.modified_on`; string, required) — When the Keyless SSL was last modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
  - `name` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.result.name`; string, required) — The keyless SSL name.
    - maxLength: `180` · example: `"example.com Keyless SSL"`
  - `permissions` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.result.permissions`; array of string, required) — Available permissions for the Keyless SSL for the current user requesting the item.
    - example: `["#ssl:read","#ssl:edit"]`
  - `port` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.result.port`; number, required) — The keyless SSL port used to communicate between Cloudflare and the client's Keyless SSL server.
    - maxLength: `65535` · default: `24008` · example: `24008`
  - `status` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.result.status`; string, required) — Status of the Keyless SSL.
    - one of `"active"`, `"deleted"` · example: `"active"`
  - `tunnel` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.result.tunnel`; object, optional) — Configuration for using Keyless SSL through a Cloudflare Tunnel.
    - `private_ip` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.result.tunnel.private_ip`; string, required) — Private IP of the Key Server Host.
      - example: `"10.0.0.1"`
    - `vnet_id` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.200.result.tunnel.vnet_id`; string, required) — Cloudflare Tunnel Virtual Network ID.
      - example: `"7365377a-85a4-4390-9480-531ef7dc7a3c"`

### 4XX

Edit Keyless SSL Configuration response failure.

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

- `errors` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`keyless-ssl-for-a-zone-edit-keyless-ssl-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/keyless-certificates/methods/edit/index.md
