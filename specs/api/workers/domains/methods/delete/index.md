---
title: "Detach Worker Domain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Detach Worker Domain

Path: API Reference › Workers › Domains

`DELETE /accounts/{account_id}/workers/domains/{domain_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/domains/{domain_id}`

Detaches a domain from a Worker. Both the Worker and all of its previews are no longer routable using this domain.

Accepted token permissions (at least one required): `Workers Admin`, `Workers Scripts Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers.domains.delete.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `domain_id` (`workers.domains.delete.path.domain_id`; string, required) — ID of the domain.
  - example: `"dbe10b4bc17c295377eabd600e1787fd"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/domains/$DOMAIN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const domain = await client.workers.domains.delete('dbe10b4bc17c295377eabd600e1787fd', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(domain.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
domain = client.workers.domains.delete(
    domain_id="dbe10b4bc17c295377eabd600e1787fd",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(domain.errors)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workers"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  domain, err := client.Workers.Domains.Delete(
    context.TODO(),
    "dbe10b4bc17c295377eabd600e1787fd",
    workers.DomainDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", domain.Errors)
}

```

### Terraform

```terraform
resource "cloudflare_workers_custom_domain" "example_workers_custom_domain" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  hostname = "app.example.com"
  service = "my-worker"
  enabled = true
  previews_enabled = false
  zone_id = "593c9c94de529bbbfaac7c53ced0447d"
  zone_name = "example.com"
}

# Import an existing cloudflare_workers_custom_domain:
# terraform import cloudflare_workers_custom_domain.example '<account_id>/<domain_id>'
```

## Responses

### 200

Detach domain response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`workers.domains.delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers.domains.delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers.domains.delete.response.200.errors.message`; string, required)
  - `documentation_url` (`workers.domains.delete.response.200.errors.documentation_url`; string, optional)
  - `source` (`workers.domains.delete.response.200.errors.source`; object, optional)
    - `pointer` (`workers.domains.delete.response.200.errors.source.pointer`; string, optional)
- `messages` (`workers.domains.delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers.domains.delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers.domains.delete.response.200.messages.message`; string, required)
  - `documentation_url` (`workers.domains.delete.response.200.messages.documentation_url`; string, optional)
  - `source` (`workers.domains.delete.response.200.messages.source`; object, optional)
    - `pointer` (`workers.domains.delete.response.200.messages.source.pointer`; string, optional)
- `success` (`workers.domains.delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Detach domain failure.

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

- `errors` (`workers.domains.delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`workers.domains.delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`workers.domains.delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`workers.domains.delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/domains/methods/delete/index.md
