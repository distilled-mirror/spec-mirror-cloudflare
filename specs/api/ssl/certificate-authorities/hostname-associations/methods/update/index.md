---
title: "Replace Hostname Associations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace Hostname Associations

Path: API Reference › SSL › Certificate Authorities › Hostname Associations

`PUT /zones/{zone_id}/certificate_authorities/hostname_associations`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/certificate_authorities/hostname_associations`

Replace Hostname Associations.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`client-certificate-for-a-zone-put-hostname-associations.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `hostnames` (`client-certificate-for-a-zone-put-hostname-associations.hostnames`; array of string, optional) — Unordered set of hostnames. Hostnames are stored as lowercase punycode.
- `mtls_certificate_id` (`client-certificate-for-a-zone-put-hostname-associations.mtls_certificate_id`; string, optional) — The UUID for a certificate that was uploaded to the mTLS Certificate Management endpoint. If no mtls_certificate_id is given, the hostnames will be associated to your active Cloudflare Managed CA.
  - maxLength: `36` · minLength: `36`

## Example request

```json
{
  "hostnames": [
    "api.example.com"
  ],
  "mtls_certificate_id": "stringstringstringstringstringstring"
}
```

## Code samples

### cf CLI

```cf
cf ssl certificate-authorities hostname-associations update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/certificate_authorities/hostname_associations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const hostnameAssociation = await client.certificateAuthorities.hostnameAssociations.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(hostnameAssociation.hostnames);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
hostname_association = client.certificate_authorities.hostname_associations.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(hostname_association.hostnames)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/certificate_authorities"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  hostnameAssociation, err := client.CertificateAuthorities.HostnameAssociations.Update(context.TODO(), certificate_authorities.HostnameAssociationUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    TLSHostnameAssociation: certificate_authorities.TLSHostnameAssociationParam{

    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", hostnameAssociation.Hostnames)
}

```

### Terraform

```terraform
resource "cloudflare_certificate_authorities_hostname_associations" "example_certificate_authorities_hostname_associations" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  hostnames = ["api.example.com"]
  mtls_certificate_id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}

# Import an existing cloudflare_certificate_authorities_hostname_associations:
# terraform import cloudflare_certificate_authorities_hostname_associations.example '<zone_id>'
```

## Responses

### 200

Replace Hostname Associations Response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "hostnames": [
      "api.example.com"
    ]
  }
}
```

- `errors` (`client-certificate-for-a-zone-put-hostname-associations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`client-certificate-for-a-zone-put-hostname-associations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`client-certificate-for-a-zone-put-hostname-associations.response.200.errors.message`; string, required)
  - `documentation_url` (`client-certificate-for-a-zone-put-hostname-associations.response.200.errors.documentation_url`; string, optional)
  - `source` (`client-certificate-for-a-zone-put-hostname-associations.response.200.errors.source`; object, optional)
    - `pointer` (`client-certificate-for-a-zone-put-hostname-associations.response.200.errors.source.pointer`; string, optional)
- `messages` (`client-certificate-for-a-zone-put-hostname-associations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`client-certificate-for-a-zone-put-hostname-associations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`client-certificate-for-a-zone-put-hostname-associations.response.200.messages.message`; string, required)
  - `documentation_url` (`client-certificate-for-a-zone-put-hostname-associations.response.200.messages.documentation_url`; string, optional)
  - `source` (`client-certificate-for-a-zone-put-hostname-associations.response.200.messages.source`; object, optional)
    - `pointer` (`client-certificate-for-a-zone-put-hostname-associations.response.200.messages.source.pointer`; string, optional)
- `success` (`client-certificate-for-a-zone-put-hostname-associations.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`client-certificate-for-a-zone-put-hostname-associations.response.200.result`; object, optional)
  - `hostnames` (`client-certificate-for-a-zone-put-hostname-associations.response.200.result.hostnames`; array of string, optional, nullable) — Hostnames are returned in lowercase punycode, in no particular order. Null when there are no associations.

### 4XX

Replace Hostname Associations Response Failure.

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

- `errors` (`client-certificate-for-a-zone-put-hostname-associations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`client-certificate-for-a-zone-put-hostname-associations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`client-certificate-for-a-zone-put-hostname-associations.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`client-certificate-for-a-zone-put-hostname-associations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/certificate-authorities/hostname-associations/methods/update/index.md
