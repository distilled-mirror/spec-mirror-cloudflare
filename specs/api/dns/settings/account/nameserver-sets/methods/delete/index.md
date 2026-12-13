---
title: "Delete Custom Nameserver Set"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Custom Nameserver Set

Path: API Reference › DNS › Settings › Account › Nameserver Sets

`DELETE /accounts/{account_id}/dns_settings/nameserver_sets/{nameserver_set_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dns_settings/nameserver_sets/{nameserver_set_id}`

Deletes an unassigned Custom Nameserver Set. For details, refer to [Nameserver sets](https://developers.cloudflare.com/dns/nameservers/custom-nameservers/nameserver-sets/).

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`dns-settings-for-an-account-delete-custom-nameserver-set.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `nameserver_set_id` (`dns-settings-for-an-account-delete-custom-nameserver-set.path.nameserver_set_id`; string, required) — Identifier for a nameserver set.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"0123456789abcdef0123456789abcdef"`

## Code samples

### cf CLI

```cf
cf dns settings account nameserver-sets delete <nameserver-set-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dns_settings/nameserver_sets/$NAMESERVER_SET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const nameserverSet = await client.dns.settings.account.nameserverSets.delete(
  '0123456789abcdef0123456789abcdef',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(nameserverSet.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
nameserver_set = client.dns.settings.account.nameserver_sets.delete(
    nameserver_set_id="0123456789abcdef0123456789abcdef",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(nameserver_set.id)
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
  nameserverSet, err := client.DNS.Settings.Account.NameserverSets.Delete(
    context.TODO(),
    "0123456789abcdef0123456789abcdef",
    dns.SettingAccountNameserverSetDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", nameserverSet.ID)
}

```

## Responses

### 200

Returns the identifier of the deleted Custom Nameserver Set.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "0123456789abcdef0123456789abcdef"
  }
}
```

- `errors` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.errors.source`; object, optional)
    - `pointer` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.messages.source`; object, optional)
    - `pointer` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.result`; object, required)
  - `id` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.200.result.id`; string, required) — Identifier for a nameserver set.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"0123456789abcdef0123456789abcdef"`

### 4XX

Returns an error when the Custom Nameserver Set cannot be deleted.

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

- `errors` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dns-settings-for-an-account-delete-custom-nameserver-set.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns/settings/account/nameserver-sets/methods/delete/index.md
