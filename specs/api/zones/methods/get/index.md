---
title: "Zone Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Zone Details

Path: API Reference › Zones

`GET /zones/{zone_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}`

Retrieves detailed information about a specific zone identified by its zone ID.

Returns zone configuration, status, nameservers, and associated metadata.

Accepted token permissions (at least one required): `Hostname Bindings Write`, `Hostname Bindings Read`, `Observability Write`, `Observability Read`, `Zone Security Insights Partner Assets Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Registrar Sandbox Domains Read`, `Registrar Sandbox Domains Admin`, `Precursor Write`, `Precursor Read`, `Account Abuse Protection PII Read`, `Registrar Domains Admin`, `Zone Security Center Insights Write`, `Zone Security Center Insights Read`, `Access: Policies Write`, `Access: Policies Read`, `Access: Apps Write`, `Access: Apps Revoke`, `Access: Apps Read`, `Registrar Domains Read`, `Trust and Safety Write`, `Trust and Safety Read`, `Zero Trust: PII Read`, `Zaraz Edit`, `Zaraz Read`, `Zaraz Admin`, `Access: Apps and Policies Revoke`, `Access: Apps and Policies Write`, `Access: Apps and Policies Read`, `Access: Mutual TLS Certificates Write`, `Access: Organizations, Identity Providers, and Groups Write`, `Zone Settings Write`, `Zone Settings Read`, `Zone Read`, `DNS Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Zone Write`, `Workers Routes Write`, `Workers Routes Read`, `Stream Write`, `Stream Read`, `SSL and Certificates Write`, `SSL and Certificates Read`, `Logs Write`, `Logs Read`, `Cache Purge`, `Page Rules Write`, `Page Rules Read`, `Load Balancers Write`, `Load Balancers Read`, `Firewall Services Write`, `Firewall Services Read`, `DNS Write`, `Apps Write`, `Analytics Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zones-0-get.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zones get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const zone = await client.zones.get({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(zone.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
zone = client.zones.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(zone.id)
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
  zone, err := client.Zones.Get(context.TODO(), zones.ZoneGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", zone.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zone" "example_zone" {
  account = {
    id = "023e105f4ecef8ad9ca31a8372d0c353"
  }
  name = "example.com"
  type = "full"
}

# Import an existing cloudflare_zone:
# terraform import cloudflare_zone.example '<zone_id>'

data "cloudflare_zone" "example_zone" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Zone Details response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
}
```

- `errors` (`zones-0-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zones-0-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zones-0-get.response.200.errors.message`; string, required)
- `messages` (`zones-0-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zones-0-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zones-0-get.response.200.messages.message`; string, required)
- `success` (`zones-0-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`zones-0-get.response.200.result`; object, optional)
  - `account` (`zones-0-get.response.200.result.account`; object, required) — The account the zone belongs to.
    - `id` (`zones-0-get.response.200.result.account.id`; string, optional) — Identifier
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `name` (`zones-0-get.response.200.result.account.name`; string, optional) — The name of the account.
      - example: `"Example Account Name"`
  - `activated_on` (`zones-0-get.response.200.result.activated_on`; string, required, nullable) — The last time proof of ownership was detected and the zone was made active.
    - format: `date-time` · example: `"2014-01-02T00:01:00.12345Z"`
  - `created_on` (`zones-0-get.response.200.result.created_on`; string, required) — When the zone was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `development_mode` (`zones-0-get.response.200.result.development_mode`; number, required) — The interval (in seconds) from when development mode expires (positive integer) or last expired (negative integer) for the domain. If development mode has never been enabled, this value is 0.
    - example: `7200`
  - `id` (`zones-0-get.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `meta` (`zones-0-get.response.200.result.meta`; object, required) — Metadata about the zone.
    - `cdn_only` (`zones-0-get.response.200.result.meta.cdn_only`; boolean, optional) — The zone is only configured for CDN.
      - example: `true`
    - `custom_certificate_quota` (`zones-0-get.response.200.result.meta.custom_certificate_quota`; integer, optional) — Number of Custom Certificates the zone can have.
      - example: `1`
    - `dns_only` (`zones-0-get.response.200.result.meta.dns_only`; boolean, optional) — The zone is only configured for DNS.
      - example: `true`
    - `foundation_dns` (`zones-0-get.response.200.result.meta.foundation_dns`; boolean, optional) — The zone is setup with Foundation DNS.
      - example: `true`
    - `page_rule_quota` (`zones-0-get.response.200.result.meta.page_rule_quota`; integer, optional) — Number of Page Rules a zone can have.
      - example: `100`
    - `phishing_detected` (`zones-0-get.response.200.result.meta.phishing_detected`; boolean, optional) — The zone has been flagged for phishing.
      - example: `false`
    - `step` (`zones-0-get.response.200.result.meta.step`; integer, optional)
      - example: `2`
  - `modified_on` (`zones-0-get.response.200.result.modified_on`; string, required) — When the zone was last modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`zones-0-get.response.200.result.name`; string, required) — The domain name. Per [RFC 1035](https://datatracker.ietf.org/doc/html/rfc1035#section-2.3.4) the overall zone name can be up to 253 characters, with each segment ("label") not exceeding 63 characters.
    - maxLength: `253` · pattern: `^([a-zA-Z0-9][\-a-zA-Z0-9]*\.)+[\-a-zA-Z0-9]{2,20}$` · example: `"example.com"`
  - `name_servers` (`zones-0-get.response.200.result.name_servers`; array of string, required) — The name servers Cloudflare assigns to a zone.
    - format: `hostname` · example: `["bob.ns.cloudflare.com","lola.ns.cloudflare.com"]`
  - `original_dnshost` (`zones-0-get.response.200.result.original_dnshost`; string, required, nullable) — DNS host at the time of switching to Cloudflare.
    - maxLength: `50` · example: `"NameCheap"`
  - `original_name_servers` (`zones-0-get.response.200.result.original_name_servers`; array of string, required, nullable) — Original name servers before moving to Cloudflare.
    - format: `hostname` · example: `["ns1.originaldnshost.com","ns2.originaldnshost.com"]`
  - `original_registrar` (`zones-0-get.response.200.result.original_registrar`; string, required, nullable) — Registrar for the domain at the time of switching to Cloudflare.
    - example: `"GoDaddy"`
  - `owner` (`zones-0-get.response.200.result.owner`; object, required) — The owner of the zone.
    - `id` (`zones-0-get.response.200.result.owner.id`; string, optional) — Identifier
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `name` (`zones-0-get.response.200.result.owner.name`; string, optional) — Name of the owner.
      - example: `"Example Org"`
    - `type` (`zones-0-get.response.200.result.owner.type`; string, optional) — The type of owner.
      - example: `"organization"`
  - `plan` (`zones-0-get.response.200.result.plan`; object, required, deprecated) — A Zones subscription information.
    - `can_subscribe` (`zones-0-get.response.200.result.plan.can_subscribe`; boolean, optional) — States if the subscription can be activated.
      - example: `false`
    - `currency` (`zones-0-get.response.200.result.plan.currency`; string, optional) — The denomination of the customer.
      - example: `"USD"`
    - `externally_managed` (`zones-0-get.response.200.result.plan.externally_managed`; boolean, optional) — If this Zone is managed by another company.
      - example: `false`
    - `frequency` (`zones-0-get.response.200.result.plan.frequency`; string, optional) — How often the customer is billed.
      - example: `"monthly"`
    - `id` (`zones-0-get.response.200.result.plan.id`; string, optional) — Identifier
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `is_subscribed` (`zones-0-get.response.200.result.plan.is_subscribed`; boolean, optional) — States if the subscription active.
      - example: `false`
    - `legacy_discount` (`zones-0-get.response.200.result.plan.legacy_discount`; boolean, optional) — If the legacy discount applies to this Zone.
      - example: `false`
    - `legacy_id` (`zones-0-get.response.200.result.plan.legacy_id`; string, optional) — The legacy name of the plan.
      - example: `"free"`
    - `name` (`zones-0-get.response.200.result.plan.name`; string, optional) — Name of the owner.
      - example: `"Example Org"`
    - `price` (`zones-0-get.response.200.result.plan.price`; number, optional) — How much the customer is paying.
      - example: `10.99`
  - `cname_suffix` (`zones-0-get.response.200.result.cname_suffix`; string, optional) — Allows the customer to use a custom apex. *Tenants Only Configuration*.
    - example: `"cdn.cloudflare.com"`
  - `paused` (`zones-0-get.response.200.result.paused`; boolean, optional) — Indicates whether the zone is only using Cloudflare DNS services. A true value means the zone will not receive security or performance benefits.
    - default: `false`
  - `permissions` (`zones-0-get.response.200.result.permissions`; array of string, optional, deprecated) — Legacy permissions based on legacy user membership information.
  - `status` (`zones-0-get.response.200.result.status`; string, optional) — The zone status on Cloudflare.
    - one of `"initializing"`, `"pending"`, `"active"`, `"moved"` · example: `"active"`
  - `tenant` (`zones-0-get.response.200.result.tenant`; object, optional) — The root organizational unit that this zone belongs to (such as a tenant or organization).
    - `id` (`zones-0-get.response.200.result.tenant.id`; string, optional) — Identifier
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `name` (`zones-0-get.response.200.result.tenant.name`; string, optional) — The name of the Tenant account.
      - example: `"Example Account Name"`
  - `tenant_unit` (`zones-0-get.response.200.result.tenant_unit`; object, optional) — The immediate parent organizational unit that this zone belongs to (such as under a tenant or sub-organization).
    - `id` (`zones-0-get.response.200.result.tenant_unit.id`; string, optional) — Identifier
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `type` (`zones-0-get.response.200.result.type`; string, optional) — A full zone implies that DNS is hosted with Cloudflare. A partial zone is typically a partner-hosted zone or a CNAME setup.
    - one of `"full"`, `"partial"`, `"secondary"`, `"internal"` · default: `"full"` · example: `"full"`
  - `vanity_name_servers` (`zones-0-get.response.200.result.vanity_name_servers`; array of string, optional) — An array of domains used for custom name servers. This is only available for Business and Enterprise plans.
    - format: `hostname` · maxLength: `253` · default: `[]` · example: `["ns1.example.com","ns2.example.com"]`
  - `verification_key` (`zones-0-get.response.200.result.verification_key`; string, optional) — Verification key for partial zone setup.
    - example: `"284344499-1084221259"`

### 4XX

Zone Details response failure.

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

- `errors` (`zones-0-get.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zones-0-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zones-0-get.response.4XX.result`; object, required, nullable)
- `success` (`zones-0-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/methods/get/index.md
