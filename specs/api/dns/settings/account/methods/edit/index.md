---
title: "Update DNS Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update DNS Settings

Path: API Reference › DNS › Settings › Account

`PATCH /{account_or_zone}/{account_or_zone_id}/dns_settings`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/dns_settings`

Update DNS settings for an account or zone

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`dns-settings-for-an-account-update-dns-settings.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`dns-settings-for-an-account-update-dns-settings.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `enforce_dns_only` (`dns-settings-for-an-account-update-dns-settings.enforce_dns_only`; boolean, optional) — When enabled, forces all proxied DNS records in the account to behave as DNS-only at the edge, regardless of each record's individual proxy setting. Note that this account-level override does not modify the records themselves; it only affects how they are served at the edge. See more on [Enforce DNS-only](https://developers.cloudflare.com/dns/proxy-status/enforce-dns-only).
  - example: `false`
- `zone_defaults` (`dns-settings-for-an-account-update-dns-settings.zone_defaults`; object, optional) — Default settings for new zones created in this account.
  - `flatten_all_cnames` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.flatten_all_cnames`; boolean, optional) — Whether to flatten all CNAME records in the zone. Note that, due to DNS limitations, a CNAME record at the zone apex will always be flattened.
    - example: `false`
  - `internal_dns` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.internal_dns`; object, optional) — Settings for this internal zone.
    - `reference_zone_id` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.internal_dns.reference_zone_id`; string, optional) — The ID of the zone to fallback to.
      - example: `{"description":"Identifier.","example":"023e105f4ecef8ad9ca31a8372d0c353","maxLength":32,"type":"string","x-auditable":true}`
  - `multi_provider` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.multi_provider`; boolean, optional) — Whether to enable multi-provider DNS, which causes Cloudflare to activate the zone even when non-Cloudflare NS records exist, and to respect NS records at the zone apex during outbound zone transfers.
    - example: `false`
  - `ns_ttl` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.ns_ttl`; number, optional) — The time to live (TTL) of the zone's nameserver (NS) records.
    - maximum: `86400` · minimum: `30` · example: `86400`
  - `secondary_overrides` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.secondary_overrides`; boolean, optional) — Allows a Secondary DNS zone to use (proxied) override records and CNAME flattening at the zone apex.
    - example: `false`
  - `soa` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.soa`; object, optional) — Components of the zone's SOA record.
    - `expire` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.soa.expire`; number, optional) — Time in seconds of being unable to query the primary server after which secondary servers should stop serving the zone.
      - maximum: `2419200` · minimum: `86400` · example: `604800`
    - `min_ttl` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.soa.min_ttl`; number, optional) — The time to live (TTL) for negative caching of records within the zone.
      - maximum: `86400` · minimum: `60` · example: `1800`
    - `mname` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.soa.mname`; string, optional, nullable) — The primary nameserver, which may be used for outbound zone transfers. If null, a Cloudflare-assigned value will be used.
      - example: `"kristina.ns.cloudflare.com"`
    - `refresh` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.soa.refresh`; number, optional) — Time in seconds after which secondary servers should re-check the SOA record to see if the zone has been updated.
      - maximum: `86400` · minimum: `600` · example: `10000`
    - `retry` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.soa.retry`; number, optional) — Time in seconds after which secondary servers should retry queries after the primary server was unresponsive.
      - maximum: `86400` · minimum: `600` · example: `2400`
    - `rname` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.soa.rname`; string, optional) — The email address of the zone administrator, with the first label representing the local part of the email address.
      - example: `"admin.example.com"`
    - `ttl` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.soa.ttl`; number, optional) — The time to live (TTL) of the SOA record itself.
      - maximum: `86400` · minimum: `300` · example: `3600`
  - `zone_mode` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.zone_mode`; string, optional) — Whether the zone mode is a regular or CDN/DNS only zone.
    - one of `"standard"`, `"cdn_only"`, `"dns_only"` · example: `"dns_only"`
  - `nameservers` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.nameservers`; object, optional) — Settings determining the nameservers through which the zone should be available.
    - `type` (`dns-settings-for-an-account-update-dns-settings.zone_defaults.nameservers.type`; string, optional) — Nameserver type
      - one of `"cloudflare.standard"`, `"cloudflare.advanced"`, `"cloudflare.standard.random"`, `"custom.account"`, `"custom.tenant"` · example: `"cloudflare.standard"`

## Example request

```json
{
  "enforce_dns_only": false,
  "zone_defaults": {
    "flatten_all_cnames": false,
    "internal_dns": {
      "reference_zone_id": {
        "description": "Identifier.",
        "example": "023e105f4ecef8ad9ca31a8372d0c353",
        "maxLength": 32,
        "type": "string",
        "x-auditable": true
      }
    },
    "multi_provider": false,
    "ns_ttl": 86400,
    "secondary_overrides": false,
    "soa": {
      "expire": 604800,
      "min_ttl": 1800,
      "mname": "kristina.ns.cloudflare.com",
      "refresh": 10000,
      "retry": 2400,
      "rname": "admin.example.com",
      "ttl": 3600
    },
    "zone_mode": "dns_only",
    "nameservers": {
      "type": "cloudflare.standard"
    }
  }
}
```

## Code samples

### cf CLI

```cf
cf dns settings account edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/dns_settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enforce_dns_only":false}'
```

### TypeScript (account)

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.dns.settings.account.edit({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.zone_defaults);
```

### TypeScript (zone)

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.dns.settings.zone.edit({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.multi_provider);
```

### Python (account)

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.dns.settings.account.edit(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.zone_defaults)
```

### Python (zone)

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.dns.settings.zone.edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.multi_provider)
```

### Go (account)

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/dns"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.DNS.Settings.Account.Edit(context.TODO(), dns.SettingAccountEditParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ZoneDefaults)
}

```

### Go (zone)

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/dns"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.DNS.Settings.Zone.Edit(context.TODO(), dns.SettingZoneEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.MultiProvider)
}

```

### Terraform

```terraform
resource "cloudflare_account_dns_settings" "example_account_dns_settings" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  enforce_dns_only = false
  zone_defaults = {
    flatten_all_cnames = false
    internal_dns = {
      reference_zone_id = "reference_zone_id"
    }
    multi_provider = false
    nameservers = {
      type = "cloudflare.standard"
    }
    ns_ttl = 86400
    secondary_overrides = false
    soa = {
      expire = 604800
      min_ttl = 1800
      mname = "kristina.ns.cloudflare.com"
      refresh = 10000
      retry = 2400
      rname = "admin.example.com"
      ttl = 3600
    }
    zone_mode = "dns_only"
  }
}

resource "cloudflare_zone_dns_settings" "example_zone_dns_settings" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  flatten_all_cnames = false
  internal_dns = {
    reference_zone_id = "reference_zone_id"
  }
  multi_provider = false
  nameservers = {
    type = "cloudflare.standard"
  }
  ns_ttl = 86400
  secondary_overrides = false
  soa = {
    expire = 604800
    min_ttl = 1800
    mname = "kristina.ns.cloudflare.com"
    refresh = 10000
    retry = 2400
    rname = "admin.example.com"
    ttl = 3600
  }
  zone_mode = "dns_only"
}
```

## Responses

### 200

Show DNS Settings response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "enforce_dns_only": false,
    "zone_defaults": {
      "flatten_all_cnames": false,
      "internal_dns": {
        "reference_zone_id": {
          "description": "Identifier.",
          "example": "023e105f4ecef8ad9ca31a8372d0c353",
          "maxLength": 32,
          "type": "string",
          "x-auditable": true
        }
      },
      "multi_provider": false,
      "ns_ttl": 86400,
      "secondary_overrides": false,
      "soa": {
        "expire": 604800,
        "min_ttl": 1800,
        "mname": "kristina.ns.cloudflare.com",
        "refresh": 10000,
        "retry": 2400,
        "rname": "admin.example.com",
        "ttl": 3600
      },
      "zone_mode": "dns_only",
      "nameservers": {
        "type": "cloudflare.standard"
      }
    }
  }
}
```

- `errors` (`dns-settings-for-an-account-update-dns-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-settings-for-an-account-update-dns-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-settings-for-an-account-update-dns-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-settings-for-an-account-update-dns-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-settings-for-an-account-update-dns-settings.response.200.errors.source`; object, optional)
    - `pointer` (`dns-settings-for-an-account-update-dns-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-settings-for-an-account-update-dns-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-settings-for-an-account-update-dns-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-settings-for-an-account-update-dns-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-settings-for-an-account-update-dns-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-settings-for-an-account-update-dns-settings.response.200.messages.source`; object, optional)
    - `pointer` (`dns-settings-for-an-account-update-dns-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-settings-for-an-account-update-dns-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dns-settings-for-an-account-update-dns-settings.response.200.result`; object, required)
  - `zone_defaults` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults`; object, required) — Default settings for new zones created in this account.
    - `flatten_all_cnames` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.flatten_all_cnames`; boolean, required) — Whether to flatten all CNAME records in the zone. Note that, due to DNS limitations, a CNAME record at the zone apex will always be flattened.
      - example: `false`
    - `internal_dns` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.internal_dns`; object, required) — Settings for this internal zone.
      - `reference_zone_id` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.internal_dns.reference_zone_id`; string, required) — The ID of the zone to fallback to.
        - example: `{"description":"Identifier.","example":"023e105f4ecef8ad9ca31a8372d0c353","maxLength":32,"type":"string","x-auditable":true}`
    - `multi_provider` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.multi_provider`; boolean, required) — Whether to enable multi-provider DNS, which causes Cloudflare to activate the zone even when non-Cloudflare NS records exist, and to respect NS records at the zone apex during outbound zone transfers.
      - example: `false`
    - `ns_ttl` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.ns_ttl`; number, required) — The time to live (TTL) of the zone's nameserver (NS) records.
      - maximum: `86400` · minimum: `30` · example: `86400`
    - `secondary_overrides` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.secondary_overrides`; boolean, required) — Allows a Secondary DNS zone to use (proxied) override records and CNAME flattening at the zone apex.
      - example: `false`
    - `soa` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.soa`; object, required) — Components of the zone's SOA record.
      - `expire` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.soa.expire`; number, required) — Time in seconds of being unable to query the primary server after which secondary servers should stop serving the zone.
        - maximum: `2419200` · minimum: `86400` · example: `604800`
      - `min_ttl` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.soa.min_ttl`; number, required) — The time to live (TTL) for negative caching of records within the zone.
        - maximum: `86400` · minimum: `60` · example: `1800`
      - `mname` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.soa.mname`; string, required, nullable) — The primary nameserver, which may be used for outbound zone transfers. If null, a Cloudflare-assigned value will be used.
        - example: `"kristina.ns.cloudflare.com"`
      - `refresh` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.soa.refresh`; number, required) — Time in seconds after which secondary servers should re-check the SOA record to see if the zone has been updated.
        - maximum: `86400` · minimum: `600` · example: `10000`
      - `retry` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.soa.retry`; number, required) — Time in seconds after which secondary servers should retry queries after the primary server was unresponsive.
        - maximum: `86400` · minimum: `600` · example: `2400`
      - `rname` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.soa.rname`; string, required) — The email address of the zone administrator, with the first label representing the local part of the email address.
        - example: `"admin.example.com"`
      - `ttl` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.soa.ttl`; number, required) — The time to live (TTL) of the SOA record itself.
        - maximum: `86400` · minimum: `300` · example: `3600`
    - `zone_mode` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.zone_mode`; string, required) — Whether the zone mode is a regular or CDN/DNS only zone.
      - one of `"standard"`, `"cdn_only"`, `"dns_only"` · example: `"dns_only"`
    - `nameservers` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.nameservers`; object, required) — Settings determining the nameservers through which the zone should be available.
      - `type` (`dns-settings-for-an-account-update-dns-settings.response.200.result.zone_defaults.nameservers.type`; string, required) — Nameserver type
        - one of `"cloudflare.standard"`, `"cloudflare.advanced"`, `"cloudflare.standard.random"`, `"custom.account"`, `"custom.tenant"` · example: `"cloudflare.standard"`
  - `enforce_dns_only` (`dns-settings-for-an-account-update-dns-settings.response.200.result.enforce_dns_only`; boolean, optional) — When enabled, forces all proxied DNS records in the account to behave as DNS-only at the edge, regardless of each record's individual proxy setting. Note that this account-level override does not modify the records themselves; it only affects how they are served at the edge. See more on [Enforce DNS-only](https://developers.cloudflare.com/dns/proxy-status/enforce-dns-only).
    - example: `false`

### 4XX

Show DNS Settings response failure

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

- `errors` (`dns-settings-for-an-account-update-dns-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-settings-for-an-account-update-dns-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`dns-settings-for-an-account-update-dns-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`dns-settings-for-an-account-update-dns-settings.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/dns/settings/account/methods/edit/index.md
