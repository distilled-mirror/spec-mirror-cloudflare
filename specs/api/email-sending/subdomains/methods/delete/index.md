---
title: "Delete a sending subdomain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a sending subdomain

Path: API Reference › Email Sending › Subdomains

`DELETE /zones/{zone_id}/email/sending/subdomains/{subdomain_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/email/sending/subdomains/{subdomain_id}`

Disables sending on a subdomain and removes its DNS records. If routing is still active on the subdomain, only sending is disabled.

Accepted token permissions (at least one required): `Email Sending Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `subdomain_id` (`email-sending-subdomains-delete-sending-subdomain.path.subdomain_id`; string, required) — Sending subdomain identifier.
  - maxLength: `32` · example: `"aabbccdd11223344aabbccdd11223344"`
- `zone_id` (`email-sending-subdomains-delete-sending-subdomain.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf email-sending subdomains delete <subdomain-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/email/sending/subdomains/$SUBDOMAIN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const subdomain = await client.emailSending.subdomains.delete('aabbccdd11223344aabbccdd11223344', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(subdomain.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
subdomain = client.email_sending.subdomains.delete(
    subdomain_id="aabbccdd11223344aabbccdd11223344",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(subdomain.errors)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/email_sending"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  subdomain, err := client.EmailSending.Subdomains.Delete(
    context.TODO(),
    "aabbccdd11223344aabbccdd11223344",
    email_sending.SubdomainDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", subdomain.Errors)
}

```

### Terraform

```terraform
resource "cloudflare_email_sending_subdomain" "example_email_sending_subdomain" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "sub.example.com"
}

# Import an existing cloudflare_email_sending_subdomain:
# terraform import cloudflare_email_sending_subdomain.example '<zone_id>/<subdomain_id>'
```

## Responses

### 200

Delete a sending subdomain response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`email-sending-subdomains-delete-sending-subdomain.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-subdomains-delete-sending-subdomain.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-subdomains-delete-sending-subdomain.response.200.errors.message`; string, required)
  - `documentation_url` (`email-sending-subdomains-delete-sending-subdomain.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-sending-subdomains-delete-sending-subdomain.response.200.errors.source`; object, optional)
    - `pointer` (`email-sending-subdomains-delete-sending-subdomain.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-sending-subdomains-delete-sending-subdomain.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-subdomains-delete-sending-subdomain.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-subdomains-delete-sending-subdomain.response.200.messages.message`; string, required)
  - `documentation_url` (`email-sending-subdomains-delete-sending-subdomain.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-sending-subdomains-delete-sending-subdomain.response.200.messages.source`; object, optional)
    - `pointer` (`email-sending-subdomains-delete-sending-subdomain.response.200.messages.source.pointer`; string, optional)
- `success` (`email-sending-subdomains-delete-sending-subdomain.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 404

Error 2033: sending subdomain not found.


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/subdomains/methods/delete/index.md
