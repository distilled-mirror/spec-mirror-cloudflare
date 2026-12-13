---
title: "List sending subdomains"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List sending subdomains

Path: API Reference › Email Sending › Subdomains

`GET /zones/{zone_id}/email/sending/subdomains`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/email/sending/subdomains`

Lists all sending-enabled subdomains for the zone.

Accepted token permissions (at least one required): `Email Sending Write`, `Email Sending Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`email-sending-subdomains-list-sending-subdomains.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf email-sending subdomains list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/email/sending/subdomains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const subdomainListResponse of client.emailSending.subdomains.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(subdomainListResponse.enabled);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_sending.subdomains.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.enabled)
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
  page, err := client.EmailSending.Subdomains.List(context.TODO(), email_sending.SubdomainListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_email_sending_subdomains" "example_email_sending_subdomains" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List sending subdomains response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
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
  ]
}
```

- `errors` (`email-sending-subdomains-list-sending-subdomains.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-subdomains-list-sending-subdomains.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-subdomains-list-sending-subdomains.response.200.errors.message`; string, required)
  - `documentation_url` (`email-sending-subdomains-list-sending-subdomains.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-sending-subdomains-list-sending-subdomains.response.200.errors.source`; object, optional)
    - `pointer` (`email-sending-subdomains-list-sending-subdomains.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-sending-subdomains-list-sending-subdomains.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-subdomains-list-sending-subdomains.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-subdomains-list-sending-subdomains.response.200.messages.message`; string, required)
  - `documentation_url` (`email-sending-subdomains-list-sending-subdomains.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-sending-subdomains-list-sending-subdomains.response.200.messages.source`; object, optional)
    - `pointer` (`email-sending-subdomains-list-sending-subdomains.response.200.messages.source.pointer`; string, optional)
- `success` (`email-sending-subdomains-list-sending-subdomains.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`email-sending-subdomains-list-sending-subdomains.response.200.result_info`; object, optional)
  - `count` (`email-sending-subdomains-list-sending-subdomains.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`email-sending-subdomains-list-sending-subdomains.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`email-sending-subdomains-list-sending-subdomains.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`email-sending-subdomains-list-sending-subdomains.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`email-sending-subdomains-list-sending-subdomains.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`email-sending-subdomains-list-sending-subdomains.response.200.result`; array of unknown, optional)
  - `enabled` (`email-sending-subdomains-list-sending-subdomains.response.200.result.enabled`; boolean, required) — Whether Email Sending is enabled on this subdomain.
    - example: `true`
  - `name` (`email-sending-subdomains-list-sending-subdomains.response.200.result.name`; string, required) — The exact domain name or a leftmost wildcard such as `*.example.com`.
    - example: `"sub.example.com"`
  - `tag` (`email-sending-subdomains-list-sending-subdomains.response.200.result.tag`; string, required) — Sending subdomain identifier.
    - maxLength: `32` · example: `"aabbccdd11223344aabbccdd11223344"`
  - `created` (`email-sending-subdomains-list-sending-subdomains.response.200.result.created`; string, optional) — The date and time the destination address has been created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `dkim_selector` (`email-sending-subdomains-list-sending-subdomains.response.200.result.dkim_selector`; string, optional) — The DKIM selector used for email signing. Wildcard rows publish the selector and sign with `d=<base>`.
    - example: `"cf-bounce"`
  - `drop_suppressed_recipients` (`email-sending-subdomains-list-sending-subdomains.response.200.result.drop_suppressed_recipients`; boolean, optional) — Whether a send request that includes a recipient suppressed on this subdomain drops that recipient and still delivers to the rest, instead of failing the entire request.
    - example: `false`
  - `modified` (`email-sending-subdomains-list-sending-subdomains.response.200.result.modified`; string, optional) — The date and time the destination address was last modified.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `preview_enabled` (`email-sending-subdomains-list-sending-subdomains.response.200.result.preview_enabled`; boolean, optional) — Whether sent messages from this subdomain can be previewed in the activity log.
    - example: `true`
  - `return_path_domain` (`email-sending-subdomains-list-sending-subdomains.response.200.result.return_path_domain`; string, optional) — The return-path domain used for bounce handling. Wildcard rows use `cf-bounce.<base>`.
    - example: `"cf-bounce.sub.example.com"`

### 403

Authentication error or missing email sending read permission.


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/subdomains/methods/list/index.md
