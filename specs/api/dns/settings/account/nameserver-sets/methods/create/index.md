---
title: "Create Custom Nameserver Set"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Custom Nameserver Set

Path: API Reference › DNS › Settings › Account › Nameserver Sets

`POST /accounts/{account_id}/dns_settings/nameserver_sets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dns_settings/nameserver_sets`

Creates a named Custom Nameserver Set. Only the customer-defined name can be changed later. To change nameservers or addresses, create a new set, move any zone assignments, and delete the old set. For details, refer to [Nameserver sets](https://developers.cloudflare.com/dns/nameservers/custom-nameservers/nameserver-sets/).

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`dns-settings-for-an-account-create-custom-nameserver-set.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`dns-settings-for-an-account-create-custom-nameserver-set.name`; string, required) — Customer-defined name, unique within the account by exact string equality (case-sensitive, with no Unicode normalization). Must be valid UTF-8 and at most 255 UTF-8 bytes, not 255 characters. Only graphical Unicode characters are allowed; leading or trailing whitespace is rejected. The name can be changed without changing the set's nameservers or addresses.
  - maxLength: `255` · minLength: `1` · example: `"Production nameservers"`
- `nameservers` (`dns-settings-for-an-account-create-custom-nameserver-set.nameservers`; array of object, required) — Lists each nameserver and the number of addresses to allocate to it. Requires a unique name for each entry in the set.
  - `name` (`dns-settings-for-an-account-create-custom-nameserver-set.nameservers.name`; string, required) — A unique lowercase Punycode nameserver name within the set.
    - example: `"ns1.example.com"`
  - `ip_count` (`dns-settings-for-an-account-create-custom-nameserver-set.nameservers.ip_count`; integer, optional) — Number of IPv4 addresses and number of IPv6 addresses to allocate to this nameserver. All nameservers in an Advanced nameserver set must use the same value.
    - format: `int64` · maximum: `3` · minimum: `1` · default: `1` · example: `1`
- `advanced` (`dns-settings-for-an-account-create-custom-nameserver-set.advanced`; boolean, optional) — Whether to allocate the nameservers from distinct Advanced anycast groups.
  - default: `false` · example: `false`
- `ip_set` (`dns-settings-for-an-account-create-custom-nameserver-set.ip_set`; integer, optional) — Selects the account-specific IP set that supplies the nameserver addresses. Nameserver sets with the same `ip_set` and `advanced` value may reuse addresses; otherwise, they use disjoint address groups.
  - format: `int64` · minimum: `1` · default: `1` · example: `1`

## Example request

```json
{
  "advanced": false,
  "ip_set": 1,
  "name": "Production nameservers",
  "nameservers": [
    {
      "ip_count": 1,
      "name": "ns1.example.com"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf dns settings account nameserver-sets create \
    --name <name> \
    --nameservers <nameservers>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dns_settings/nameserver_sets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Production nameservers","nameservers":[{"name":"ns1.example.com"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const nameserverSet = await client.dns.settings.account.nameserverSets.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'Production nameservers',
  nameservers: [{ name: 'ns1.example.com' }],
});

console.log(nameserverSet);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
nameserver_set = client.dns.settings.account.nameserver_sets.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="Production nameservers",
    nameservers=[{
        "name": "ns1.example.com"
    }],
)
print(nameserver_set)
```

### Go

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
  nameserverSet, err := client.DNS.Settings.Account.NameserverSets.New(context.TODO(), dns.SettingAccountNameserverSetNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("Production nameservers"),
    Nameservers: cloudflare.F([]dns.SettingAccountNameserverSetNewParamsNameserver{dns.SettingAccountNameserverSetNewParamsNameserver{
      Name: cloudflare.F("ns1.example.com"),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", nameserverSet)
}

```

## Responses

### 200

Returns the created Custom Nameserver Set.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_on": "2026-09-01T12:00:00Z",
    "id": "0123456789abcdef0123456789abcdef",
    "ip_set": 1,
    "name": "Production nameservers",
    "advanced": false,
    "nameservers": [
      {
        "ipv4": [
          "192.0.2.1"
        ],
        "ipv6": [
          "2001:db8::1"
        ],
        "name": "ns1.example.com"
      }
    ]
  }
}
```

- `errors` (`dns-settings-for-an-account-create-custom-nameserver-set.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-settings-for-an-account-create-custom-nameserver-set.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-settings-for-an-account-create-custom-nameserver-set.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-settings-for-an-account-create-custom-nameserver-set.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-settings-for-an-account-create-custom-nameserver-set.response.200.errors.source`; object, optional)
    - `pointer` (`dns-settings-for-an-account-create-custom-nameserver-set.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-settings-for-an-account-create-custom-nameserver-set.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-settings-for-an-account-create-custom-nameserver-set.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-settings-for-an-account-create-custom-nameserver-set.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-settings-for-an-account-create-custom-nameserver-set.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-settings-for-an-account-create-custom-nameserver-set.response.200.messages.source`; object, optional)
    - `pointer` (`dns-settings-for-an-account-create-custom-nameserver-set.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-settings-for-an-account-create-custom-nameserver-set.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dns-settings-for-an-account-create-custom-nameserver-set.response.200.result`; dns-settings\_nameserver-set-response, required)
  - every option has:
    - `created_on` (`<option>.created_on`; string, required) — When the nameserver set was created.
      - format: `date-time` · example: `"2026-09-01T12:00:00Z"`
    - `id` (`<option>.id`; string, required) — Identifier for a nameserver set.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
    - `ip_set` (`<option>.ip_set`; integer, required) — Selects the account-specific IP set that supplies the nameserver addresses. Nameserver sets with the same `ip_set` and `advanced` value may reuse addresses; otherwise, they use disjoint address groups.
      - format: `int64` · minimum: `1` · default: `1` · example: `1`
    - `name` (`<option>.name`; string, required) — Customer-defined name, unique within the account by exact string equality (case-sensitive, with no Unicode normalization). Must be valid UTF-8 and at most 255 UTF-8 bytes, not 255 characters. Only graphical Unicode characters are allowed; leading or trailing whitespace is rejected. The name can be changed without changing the set's nameservers or addresses.
      - maxLength: `255` · minLength: `1` · example: `"Production nameservers"`
  - one of the following, each adding:
    - `dns-settings_nameserver-set-standard-response`
      - `advanced` (`dns-settings_nameserver-set-standard-response.advanced`; boolean, required) — Whether the nameserver set uses Advanced anycast groups.
        - one of `false` · example: `false`
      - `nameservers` (`dns-settings_nameserver-set-standard-response.nameservers`; array of object, required)
        - `ipv4` (`dns-settings_nameserver-set-standard-response.nameservers.ipv4`; array of string, required) — IPv4 addresses assigned to the nameserver.
          - format: `ipv4`
        - `ipv6` (`dns-settings_nameserver-set-standard-response.nameservers.ipv6`; array of string, required) — IPv6 addresses assigned to the nameserver.
          - format: `ipv6`
        - `name` (`dns-settings_nameserver-set-standard-response.nameservers.name`; string, required) — A unique lowercase Punycode nameserver name within the set.
          - example: `"ns1.example.com"`
    - `dns-settings_nameserver-set-advanced-response`
      - `advanced` (`dns-settings_nameserver-set-advanced-response.advanced`; boolean, required) — Whether the nameserver set uses Advanced anycast groups.
        - one of `true` · example: `true`
      - `nameservers` (`dns-settings_nameserver-set-advanced-response.nameservers`; array of object, required)
        - `ipv4` (`dns-settings_nameserver-set-advanced-response.nameservers.ipv4`; array of string, required) — IPv4 addresses assigned to the nameserver.
          - format: `ipv4`
        - `ipv4_groups` (`dns-settings_nameserver-set-advanced-response.nameservers.ipv4_groups`; array of string, required) — Advanced anycast group for each address in the corresponding address array. Entries have the same order as, and correspond one-to-one with, the addresses.
          - one of `"a"`, `"b"`, `"c"`
        - `ipv6` (`dns-settings_nameserver-set-advanced-response.nameservers.ipv6`; array of string, required) — IPv6 addresses assigned to the nameserver.
          - format: `ipv6`
        - `ipv6_groups` (`dns-settings_nameserver-set-advanced-response.nameservers.ipv6_groups`; array of string, required) — Advanced anycast group for each address in the corresponding address array. Entries have the same order as, and correspond one-to-one with, the addresses.
          - one of `"a"`, `"b"`, `"c"`
        - `name` (`dns-settings_nameserver-set-advanced-response.nameservers.name`; string, required) — A unique lowercase Punycode nameserver name within the set.
          - example: `"ns1.example.com"`

### 4XX

Returns an error when the Custom Nameserver Set cannot be created.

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

- `errors` (`dns-settings-for-an-account-create-custom-nameserver-set.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-settings-for-an-account-create-custom-nameserver-set.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dns-settings-for-an-account-create-custom-nameserver-set.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dns-settings-for-an-account-create-custom-nameserver-set.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns/settings/account/nameserver-sets/methods/create/index.md
