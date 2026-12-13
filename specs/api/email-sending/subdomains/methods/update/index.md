---
title: "Update a sending subdomain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a sending subdomain

Path: API Reference › Email Sending › Subdomains

`PATCH /zones/{zone_id}/email/sending/subdomains/{subdomain_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/email/sending/subdomains/{subdomain_id}`

Updates the activity-log preview preference for a sending subdomain.

Accepted token permissions (at least one required): `Email Sending Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `subdomain_id` (`email-sending-subdomains-update-sending-subdomain.path.subdomain_id`; string, required) — Sending subdomain identifier.
  - maxLength: `32` · example: `"aabbccdd11223344aabbccdd11223344"`
- `zone_id` (`email-sending-subdomains-update-sending-subdomain.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `drop_suppressed_recipients` (`email-sending-subdomains-update-sending-subdomain.drop_suppressed_recipients`; boolean, optional) — Whether a send request that includes a recipient suppressed on this subdomain drops that recipient and still delivers to the rest, instead of failing the entire request.
  - example: `true`
- `preview_enabled` (`email-sending-subdomains-update-sending-subdomain.preview_enabled`; boolean, optional) — Whether sent messages from this subdomain can be previewed in the activity log.
  - example: `true`

And any of the following:

- `object`
- `object`

## Example request

```json
{
  "drop_suppressed_recipients": true,
  "preview_enabled": true
}
```

## Code samples

### cf CLI

```cf
cf email-sending subdomains update <subdomain-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/email/sending/subdomains/$SUBDOMAIN_ID \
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

const response = await client.emailSending.subdomains.edit('aabbccdd11223344aabbccdd11223344', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.enabled);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.email_sending.subdomains.edit(
    subdomain_id="aabbccdd11223344aabbccdd11223344",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.enabled)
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
  response, err := client.EmailSending.Subdomains.Edit(
    context.TODO(),
    "aabbccdd11223344aabbccdd11223344",
    email_sending.SubdomainEditParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Enabled)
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

Update a sending subdomain response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created": "2014-01-02T02:20:00Z",
    "dkim_selector": "cf-bounce",
    "drop_suppressed_recipients": false,
    "enabled": true,
    "modified": "2014-01-02T02:20:00Z",
    "name": "sub.example.com",
    "preview_enabled": true,
    "return_path_domain": "cf-bounce.sub.example.com",
    "tag": "aabbccdd11223344aabbccdd11223344"
  }
}
```

- `errors` (`email-sending-subdomains-update-sending-subdomain.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-subdomains-update-sending-subdomain.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-subdomains-update-sending-subdomain.response.200.errors.message`; string, required)
  - `documentation_url` (`email-sending-subdomains-update-sending-subdomain.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-sending-subdomains-update-sending-subdomain.response.200.errors.source`; object, optional)
    - `pointer` (`email-sending-subdomains-update-sending-subdomain.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-sending-subdomains-update-sending-subdomain.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-subdomains-update-sending-subdomain.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-subdomains-update-sending-subdomain.response.200.messages.message`; string, required)
  - `documentation_url` (`email-sending-subdomains-update-sending-subdomain.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-sending-subdomains-update-sending-subdomain.response.200.messages.source`; object, optional)
    - `pointer` (`email-sending-subdomains-update-sending-subdomain.response.200.messages.source.pointer`; string, optional)
- `success` (`email-sending-subdomains-update-sending-subdomain.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email-sending-subdomains-update-sending-subdomain.response.200.result`; object, optional)
  - `enabled` (`email-sending-subdomains-update-sending-subdomain.response.200.result.enabled`; boolean, required) — Whether Email Sending is enabled on this subdomain.
    - example: `true`
  - `name` (`email-sending-subdomains-update-sending-subdomain.response.200.result.name`; string, required) — The exact domain name or a leftmost wildcard such as `*.example.com`.
    - example: `"sub.example.com"`
  - `tag` (`email-sending-subdomains-update-sending-subdomain.response.200.result.tag`; string, required) — Sending subdomain identifier.
    - maxLength: `32` · example: `"aabbccdd11223344aabbccdd11223344"`
  - `created` (`email-sending-subdomains-update-sending-subdomain.response.200.result.created`; string, optional) — The date and time the destination address has been created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `dkim_selector` (`email-sending-subdomains-update-sending-subdomain.response.200.result.dkim_selector`; string, optional) — The DKIM selector used for email signing. Wildcard rows publish the selector and sign with `d=<base>`.
    - example: `"cf-bounce"`
  - `drop_suppressed_recipients` (`email-sending-subdomains-update-sending-subdomain.response.200.result.drop_suppressed_recipients`; boolean, optional) — Whether a send request that includes a recipient suppressed on this subdomain drops that recipient and still delivers to the rest, instead of failing the entire request.
    - example: `false`
  - `modified` (`email-sending-subdomains-update-sending-subdomain.response.200.result.modified`; string, optional) — The date and time the destination address was last modified.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `preview_enabled` (`email-sending-subdomains-update-sending-subdomain.response.200.result.preview_enabled`; boolean, optional) — Whether sent messages from this subdomain can be previewed in the activity log.
    - example: `true`
  - `return_path_domain` (`email-sending-subdomains-update-sending-subdomain.response.200.result.return_path_domain`; string, optional) — The return-path domain used for bounce handling. Wildcard rows use `cf-bounce.<base>`.
    - example: `"cf-bounce.sub.example.com"`

### 404

Error 2033: sending subdomain not found.


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/subdomains/methods/update/index.md
