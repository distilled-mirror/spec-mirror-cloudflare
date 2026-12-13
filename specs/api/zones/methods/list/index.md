---
title: "List Zones"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Zones

Path: API Reference › Zones

`GET /zones`

URL: `https://api.cloudflare.com/client/v4/zones`

Lists, searches, sorts, and filters your zones. Listing zones across more than 500 accounts
is currently not allowed.

Accepted token permissions (at least one required): `Zone Zone Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `name` (`zones-get.query.name`; string, optional) — A domain name. Optional filter operators can be provided to extend refine the search: * `equal` (default) * `not_equal` * `starts_with` * `ends_with` * `contains` * `starts_with_case_sensitive` * `ends_with_case_sensitive` * `contains_case_sensitive`
  - maxLength: `253` · example: `"example.com"`
- `status` (`zones-get.query.status`; string, optional) — Specify a zone status to filter by.
  - one of `"initializing"`, `"pending"`, `"active"`, `"moved"`
- `type` (`zones-get.query.type`; array of string, optional) — Zone types to filter by. Multiple types can be specified as a comma-separated list (e.g., ?type=full,partial,secondary). When this parameter is not provided, zones with type "internal" are excluded from the results.
- `account.id` (`zones-get.query.account.id`; string, optional) — Filter by an account ID.
- `account.name` (`zones-get.query.account.name`; string, optional) — An account Name. Optional filter operators can be provided to extend refine the search: * `equal` (default) * `not_equal` * `starts_with` * `ends_with` * `contains` * `starts_with_case_sensitive` * `ends_with_case_sensitive` * `contains_case_sensitive`
  - maxLength: `253` · example: `"Dev Account"`
- `page` (`zones-get.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`zones-get.query.per_page`; number, optional) — Number of zones per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `order` (`zones-get.query.order`; string, optional) — Field to order zones by.
  - one of `"name"`, `"status"`, `"account.id"`, `"account.name"`, `"plan.id"` · example: `"status"`
- `direction` (`zones-get.query.direction`; string, optional) — Direction to order zones.
  - one of `"asc"`, `"desc"` · example: `"desc"`
- `match` (`zones-get.query.match`; string, optional) — Whether to match all search requirements or at least one (any).
  - one of `"any"`, `"all"` · default: `"all"`

## Code samples

### cf CLI

```cf
cf zones list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const zone of client.zones.list()) {
  console.log(zone.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zones.list()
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
  "github.com/cloudflare/cloudflare-go/zones"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Zones.List(context.TODO(), zones.ZoneListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zone" "example_zone" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}

data "cloudflare_zones" "example_zones" {
  account = {
    id = "id"
    name = "name"
  }
  direction = "desc"
  name = "name"
  order = "status"
  status = "initializing"
  type = ["full"]
}
```

## Responses

### 200

List Zones response.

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
      "account": {
        "id": "023e105f4ecef8ad9ca31a8372d0c353",
        "name": "Example Account Name"
      },
      "activated_on": "2014-01-02T00:01:00.12345Z",
      "cname_suffix": "cdn.cloudflare.com",
      "created_on": "2014-01-01T05:20:00.12345Z",
      "development_mode": 7200,
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "meta": {
        "cdn_only": true,
        "custom_certificate_quota": 1,
        "dns_only": true,
        "foundation_dns": true,
        "page_rule_quota": 100,
        "phishing_detected": false,
        "step": 2
      },
      "modified_on": "2014-01-01T05:20:00.12345Z",
      "name": "example.com",
      "name_servers": [
        "bob.ns.cloudflare.com",
        "lola.ns.cloudflare.com"
      ],
      "original_dnshost": "NameCheap",
      "original_name_servers": [
        "ns1.originaldnshost.com",
        "ns2.originaldnshost.com"
      ],
      "original_registrar": "GoDaddy",
      "owner": {
        "id": "023e105f4ecef8ad9ca31a8372d0c353",
        "name": "Example Org",
        "type": "organization"
      },
      "paused": false,
      "permissions": [
        "#worker:read"
      ],
      "plan": {
        "can_subscribe": false,
        "currency": "USD",
        "externally_managed": false,
        "frequency": "monthly",
        "id": "023e105f4ecef8ad9ca31a8372d0c353",
        "is_subscribed": false,
        "legacy_discount": false,
        "legacy_id": "free",
        "name": "Example Org",
        "price": 10.99
      },
      "status": "active",
      "tenant": {
        "id": "023e105f4ecef8ad9ca31a8372d0c353",
        "name": "Example Account Name"
      },
      "tenant_unit": {
        "id": "023e105f4ecef8ad9ca31a8372d0c353"
      },
      "type": "full",
      "vanity_name_servers": [
        "ns1.example.com",
        "ns2.example.com"
      ],
      "verification_key": "284344499-1084221259"
    }
  ]
}
```

- `errors` (`zones-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zones-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zones-get.response.200.errors.message`; string, required)
- `messages` (`zones-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zones-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zones-get.response.200.messages.message`; string, required)
- `success` (`zones-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result_info` (`zones-get.response.200.result_info`; object, optional)
  - `count` (`zones-get.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`zones-get.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`zones-get.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`zones-get.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`zones-get.response.200.result_info.total_pages`; number, optional) — Total number of pages
    - example: `100`
- `result` (`zones-get.response.200.result`; array of object, optional)
  - `account` (`zones-get.response.200.result.account`; object, required) — The account the zone belongs to.
    - `id` (`zones-get.response.200.result.account.id`; string, optional) — Identifier
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `name` (`zones-get.response.200.result.account.name`; string, optional) — The name of the account.
      - example: `"Example Account Name"`
  - `activated_on` (`zones-get.response.200.result.activated_on`; string, required, nullable) — The last time proof of ownership was detected and the zone was made active.
    - format: `date-time` · example: `"2014-01-02T00:01:00.12345Z"`
  - `created_on` (`zones-get.response.200.result.created_on`; string, required) — When the zone was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `development_mode` (`zones-get.response.200.result.development_mode`; number, required) — The interval (in seconds) from when development mode expires (positive integer) or last expired (negative integer) for the domain. If development mode has never been enabled, this value is 0.
    - example: `7200`
  - `id` (`zones-get.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `meta` (`zones-get.response.200.result.meta`; object, required) — Metadata about the zone.
    - `cdn_only` (`zones-get.response.200.result.meta.cdn_only`; boolean, optional) — The zone is only configured for CDN.
      - example: `true`
    - `custom_certificate_quota` (`zones-get.response.200.result.meta.custom_certificate_quota`; integer, optional) — Number of Custom Certificates the zone can have.
      - example: `1`
    - `dns_only` (`zones-get.response.200.result.meta.dns_only`; boolean, optional) — The zone is only configured for DNS.
      - example: `true`
    - `foundation_dns` (`zones-get.response.200.result.meta.foundation_dns`; boolean, optional) — The zone is setup with Foundation DNS.
      - example: `true`
    - `page_rule_quota` (`zones-get.response.200.result.meta.page_rule_quota`; integer, optional) — Number of Page Rules a zone can have.
      - example: `100`
    - `phishing_detected` (`zones-get.response.200.result.meta.phishing_detected`; boolean, optional) — The zone has been flagged for phishing.
      - example: `false`
    - `step` (`zones-get.response.200.result.meta.step`; integer, optional)
      - example: `2`
  - `modified_on` (`zones-get.response.200.result.modified_on`; string, required) — When the zone was last modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`zones-get.response.200.result.name`; string, required) — The domain name. Per [RFC 1035](https://datatracker.ietf.org/doc/html/rfc1035#section-2.3.4) the overall zone name can be up to 253 characters, with each segment ("label") not exceeding 63 characters.
    - maxLength: `253` · pattern: `^([a-zA-Z0-9][\-a-zA-Z0-9]*\.)+[\-a-zA-Z0-9]{2,20}$` · example: `"example.com"`
  - `name_servers` (`zones-get.response.200.result.name_servers`; array of string, required) — The name servers Cloudflare assigns to a zone.
    - format: `hostname` · example: `["bob.ns.cloudflare.com","lola.ns.cloudflare.com"]`
  - `original_dnshost` (`zones-get.response.200.result.original_dnshost`; string, required, nullable) — DNS host at the time of switching to Cloudflare.
    - maxLength: `50` · example: `"NameCheap"`
  - `original_name_servers` (`zones-get.response.200.result.original_name_servers`; array of string, required, nullable) — Original name servers before moving to Cloudflare.
    - format: `hostname` · example: `["ns1.originaldnshost.com","ns2.originaldnshost.com"]`
  - `original_registrar` (`zones-get.response.200.result.original_registrar`; string, required, nullable) — Registrar for the domain at the time of switching to Cloudflare.
    - example: `"GoDaddy"`
  - `owner` (`zones-get.response.200.result.owner`; object, required) — The owner of the zone.
    - `id` (`zones-get.response.200.result.owner.id`; string, optional) — Identifier
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `name` (`zones-get.response.200.result.owner.name`; string, optional) — Name of the owner.
      - example: `"Example Org"`
    - `type` (`zones-get.response.200.result.owner.type`; string, optional) — The type of owner.
      - example: `"organization"`
  - `plan` (`zones-get.response.200.result.plan`; object, required, deprecated) — A Zones subscription information.
    - `can_subscribe` (`zones-get.response.200.result.plan.can_subscribe`; boolean, optional) — States if the subscription can be activated.
      - example: `false`
    - `currency` (`zones-get.response.200.result.plan.currency`; string, optional) — The denomination of the customer.
      - example: `"USD"`
    - `externally_managed` (`zones-get.response.200.result.plan.externally_managed`; boolean, optional) — If this Zone is managed by another company.
      - example: `false`
    - `frequency` (`zones-get.response.200.result.plan.frequency`; string, optional) — How often the customer is billed.
      - example: `"monthly"`
    - `id` (`zones-get.response.200.result.plan.id`; string, optional) — Identifier
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `is_subscribed` (`zones-get.response.200.result.plan.is_subscribed`; boolean, optional) — States if the subscription active.
      - example: `false`
    - `legacy_discount` (`zones-get.response.200.result.plan.legacy_discount`; boolean, optional) — If the legacy discount applies to this Zone.
      - example: `false`
    - `legacy_id` (`zones-get.response.200.result.plan.legacy_id`; string, optional) — The legacy name of the plan.
      - example: `"free"`
    - `name` (`zones-get.response.200.result.plan.name`; string, optional) — Name of the owner.
      - example: `"Example Org"`
    - `price` (`zones-get.response.200.result.plan.price`; number, optional) — How much the customer is paying.
      - example: `10.99`
  - `cname_suffix` (`zones-get.response.200.result.cname_suffix`; string, optional) — Allows the customer to use a custom apex. *Tenants Only Configuration*.
    - example: `"cdn.cloudflare.com"`
  - `paused` (`zones-get.response.200.result.paused`; boolean, optional) — Indicates whether the zone is only using Cloudflare DNS services. A true value means the zone will not receive security or performance benefits.
    - default: `false`
  - `permissions` (`zones-get.response.200.result.permissions`; array of string, optional, deprecated) — Legacy permissions based on legacy user membership information.
  - `status` (`zones-get.response.200.result.status`; string, optional) — The zone status on Cloudflare.
    - one of `"initializing"`, `"pending"`, `"active"`, `"moved"` · example: `"active"`
  - `tenant` (`zones-get.response.200.result.tenant`; object, optional) — The root organizational unit that this zone belongs to (such as a tenant or organization).
    - `id` (`zones-get.response.200.result.tenant.id`; string, optional) — Identifier
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `name` (`zones-get.response.200.result.tenant.name`; string, optional) — The name of the Tenant account.
      - example: `"Example Account Name"`
  - `tenant_unit` (`zones-get.response.200.result.tenant_unit`; object, optional) — The immediate parent organizational unit that this zone belongs to (such as under a tenant or sub-organization).
    - `id` (`zones-get.response.200.result.tenant_unit.id`; string, optional) — Identifier
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `type` (`zones-get.response.200.result.type`; string, optional) — A full zone implies that DNS is hosted with Cloudflare. A partial zone is typically a partner-hosted zone or a CNAME setup.
    - one of `"full"`, `"partial"`, `"secondary"`, `"internal"` · default: `"full"` · example: `"full"`
  - `vanity_name_servers` (`zones-get.response.200.result.vanity_name_servers`; array of string, optional) — An array of domains used for custom name servers. This is only available for Business and Enterprise plans.
    - format: `hostname` · maxLength: `253` · default: `[]` · example: `["ns1.example.com","ns2.example.com"]`
  - `verification_key` (`zones-get.response.200.result.verification_key`; string, optional) — Verification key for partial zone setup.
    - example: `"284344499-1084221259"`

### 4XX

List Zones response failure.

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
  "result": {},
  "success": false
}
```

- `errors` (`zones-get.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zones-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zones-get.response.4XX.result`; object, required, nullable)
- `success` (`zones-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/methods/list/index.md
