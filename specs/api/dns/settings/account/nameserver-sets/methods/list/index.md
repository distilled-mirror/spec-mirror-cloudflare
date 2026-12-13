---
title: "List Custom Nameserver Sets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Custom Nameserver Sets

Path: API Reference › DNS › Settings › Account › Nameserver Sets

`GET /accounts/{account_id}/dns_settings/nameserver_sets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dns_settings/nameserver_sets`

Lists an account's Custom Nameserver Sets. For details, refer to [Nameserver sets](https://developers.cloudflare.com/dns/nameservers/custom-nameservers/nameserver-sets/).

Accepted token permissions (at least one required): `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`dns-settings-for-an-account-list-custom-nameserver-sets.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`dns-settings-for-an-account-list-custom-nameserver-sets.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`dns-settings-for-an-account-list-custom-nameserver-sets.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `1000` · minimum: `1` · default: `100` · example: `5`

## Code samples

### cf CLI

```cf
cf dns settings account nameserver-sets list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dns_settings/nameserver_sets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const nameserverSetListResponse of client.dns.settings.account.nameserverSets.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(nameserverSetListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.dns.settings.account.nameserver_sets.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page)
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
  page, err := client.DNS.Settings.Account.NameserverSets.List(context.TODO(), dns.SettingAccountNameserverSetListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Returns a list of Custom Nameserver Sets.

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
  ]
}
```

- `errors` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.errors.source`; object, optional)
    - `pointer` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.messages.source`; object, optional)
    - `pointer` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.result_info`; object, required)
  - `count` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.200.result`; array of dns-settings\_nameserver-set-response, required)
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

Returns an error when Custom Nameserver Sets cannot be listed.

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

- `errors` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dns-settings-for-an-account-list-custom-nameserver-sets.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns/settings/account/nameserver-sets/methods/list/index.md
