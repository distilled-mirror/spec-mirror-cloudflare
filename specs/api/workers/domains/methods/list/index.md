---
title: "List Worker Domains"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Worker Domains

Path: API Reference › Workers › Domains

`GET /accounts/{account_id}/workers/domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/domains`

Lists all Worker domains for an account.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers.domains.list.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `zone_id` (`workers.domains.list.query.zone_id`; string, optional) — ID of the zone containing the domain hostname.
  - example: `"593c9c94de529bbbfaac7c53ced0447d"`
- `zone_name` (`workers.domains.list.query.zone_name`; string, optional) — Name of the zone containing the domain hostname.
  - example: `"example.com"`
- `service` (`workers.domains.list.query.service`; string, optional) — Name of the Worker associated with the domain.
  - example: `"my-worker"`
- `hostname` (`workers.domains.list.query.hostname`; string, optional) — Hostname of the domain.
  - example: `"app.example.com"`
- `environment` (`workers.domains.list.query.environment`; string, optional, deprecated) — Worker environment associated with the domain.
  - example: `"production"`
- `previews_enabled` (`workers.domains.list.query.previews_enabled`; boolean, optional) — Whether previews are routable for the domain.
  - example: `false`
- `enabled` (`workers.domains.list.query.enabled`; boolean, optional) — Whether the configured hostname is routable for the domain.
  - example: `true`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const domainListResponse of client.workers.domains.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(domainListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.workers.domains.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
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
  page, err := client.Workers.Domains.List(context.TODO(), workers.DomainListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_workers_custom_domain" "example_workers_custom_domain" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  domain_id = "dbe10b4bc17c295377eabd600e1787fd"
}

data "cloudflare_workers_custom_domains" "example_workers_custom_domains" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  enabled = true
  environment = "production"
  hostname = "app.example.com"
  previews_enabled = false
  service = "my-worker"
  zone_id = "593c9c94de529bbbfaac7c53ced0447d"
  zone_name = "example.com"
}
```

## Responses

### 200

List domains response.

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
      "cert_id": "9fdf92c8-64c2-4a3d-b1af-e15304961145",
      "enabled": true,
      "environment": "production",
      "hostname": "app.example.com",
      "id": "dbe10b4bc17c295377eabd600e1787fd",
      "previews_enabled": false,
      "service": "my-worker",
      "zone_id": "593c9c94de529bbbfaac7c53ced0447d",
      "zone_name": "example.com"
    }
  ]
}
```

- `errors` (`workers.domains.list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers.domains.list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers.domains.list.response.200.errors.message`; string, required)
  - `documentation_url` (`workers.domains.list.response.200.errors.documentation_url`; string, optional)
  - `source` (`workers.domains.list.response.200.errors.source`; object, optional)
    - `pointer` (`workers.domains.list.response.200.errors.source.pointer`; string, optional)
- `messages` (`workers.domains.list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers.domains.list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers.domains.list.response.200.messages.message`; string, required)
  - `documentation_url` (`workers.domains.list.response.200.messages.documentation_url`; string, optional)
  - `source` (`workers.domains.list.response.200.messages.source`; object, optional)
    - `pointer` (`workers.domains.list.response.200.messages.source.pointer`; string, optional)
- `success` (`workers.domains.list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers.domains.list.response.200.result`; array of object, required)
  - `cert_id` (`workers.domains.list.response.200.result.cert_id`; string, required) — ID of the TLS certificate issued for the domain.
    - format: `uuid` · example: `"9fdf92c8-64c2-4a3d-b1af-e15304961145"`
  - `enabled` (`workers.domains.list.response.200.result.enabled`; boolean, required) — Whether the configured hostname is routable for the domain. If disabled, then requests to the configured hostname will not be routed to the configured Worker. If disabled, then preview routing must be enabled, and only subdomains of the configured hostname will be routable.
    - default: `true` · example: `true`
  - `environment` (`workers.domains.list.response.200.result.environment`; string, required, deprecated) — Worker environment associated with the domain.
    - example: `"production"`
  - `hostname` (`workers.domains.list.response.200.result.hostname`; string, required) — Hostname of the domain. Can be either the zone apex or a subdomain of the zone. Requests to this hostname will be routed to the configured Worker.
    - example: `"app.example.com"`
  - `id` (`workers.domains.list.response.200.result.id`; string, required) — Immutable ID of the domain.
    - example: `"dbe10b4bc17c295377eabd600e1787fd"`
  - `previews_enabled` (`workers.domains.list.response.200.result.previews_enabled`; boolean, required) — Whether previews are routable for the domain. If enabled, previews will be routable as subdomains of the configured hostname. For example, if the configured hostname is `app.example.com`, then requests to `my-feature.app.example.com` will be routed to the preview with slug `my-feature`, if such a preview exists. If preview routing is disabled, then hostname routing must be enabled.
    - default: `false` · example: `false`
  - `service` (`workers.domains.list.response.200.result.service`; string, required) — Name of the Worker associated with the domain. Requests to the configured hostname will be routed to this Worker.
    - example: `"my-worker"`
  - `zone_id` (`workers.domains.list.response.200.result.zone_id`; string, required) — ID of the zone containing the domain hostname.
    - example: `"593c9c94de529bbbfaac7c53ced0447d"`
  - `zone_name` (`workers.domains.list.response.200.result.zone_name`; string, required) — Name of the zone containing the domain hostname.
    - example: `"example.com"`
- `result_info` (`workers.domains.list.response.200.result_info`; object, optional)
  - `count` (`workers.domains.list.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`workers.domains.list.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`workers.domains.list.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`workers.domains.list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`workers.domains.list.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

List domains failure.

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

- `errors` (`workers.domains.list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`workers.domains.list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`workers.domains.list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`workers.domains.list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/domains/methods/list/index.md
