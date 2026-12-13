---
title: "List authenticator device AAGUIDs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List authenticator device AAGUIDs

Path: API Reference › Zero Trust › Access › MFA › Authenticator Catalog

`GET /accounts/{account_id}/access/authenticator_device_aaguids`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/authenticator_device_aaguids`

Returns a list of Authenticator Device AAGUIDs for MFA configuration.

Accepted token permissions (at least one required): `Access: Organizations Write`, `Access: Organizations Revoke`, `Access: Organizations Read`, `Access: Organizations, Identity Providers, and Groups Revoke`, `Zero Trust Read`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`, `Access: Organizations, Identity Providers, and Groups Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-authenticator-device-aaguids-list.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access mfa authenticator-catalog list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/authenticator_device_aaguids \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const authenticatorCatalogListResponse of client.zeroTrust.access.mfa.authenticatorCatalog.list(
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(authenticatorCatalogListResponse.aaguid);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.mfa.authenticator_catalog.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.aaguid)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Access.Mfa.AuthenticatorCatalog.List(context.TODO(), zero_trust.AccessMfaAuthenticatorCatalogListParams{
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

List authenticator device AAGUIDs response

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
      "aaguid": "2fc0579f-8113-47ea-b116-bb5a8db9202a",
      "name": "YubiKey 5 NFC"
    },
    {
      "aaguid": "fcb1bcb4-f370-078c-6993-bc24d0ae3fbe",
      "name": "Ledger Nano X FIDO2 Authenticator"
    }
  ]
}
```

- `errors` (`access-authenticator-device-aaguids-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-authenticator-device-aaguids-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-authenticator-device-aaguids-list.response.200.errors.message`; string, required)
  - `documentation_url` (`access-authenticator-device-aaguids-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-authenticator-device-aaguids-list.response.200.errors.source`; object, optional)
    - `pointer` (`access-authenticator-device-aaguids-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-authenticator-device-aaguids-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-authenticator-device-aaguids-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-authenticator-device-aaguids-list.response.200.messages.message`; string, required)
  - `documentation_url` (`access-authenticator-device-aaguids-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-authenticator-device-aaguids-list.response.200.messages.source`; object, optional)
    - `pointer` (`access-authenticator-device-aaguids-list.response.200.messages.source.pointer`; string, optional)
- `success` (`access-authenticator-device-aaguids-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`access-authenticator-device-aaguids-list.response.200.result_info`; object, optional)
  - `count` (`access-authenticator-device-aaguids-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`access-authenticator-device-aaguids-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`access-authenticator-device-aaguids-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`access-authenticator-device-aaguids-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`access-authenticator-device-aaguids-list.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`access-authenticator-device-aaguids-list.response.200.result`; array of object, optional)
  - example: `[{"aaguid":"2fc0579f-8113-47ea-b116-bb5a8db9202a","name":"YubiKey 5 NFC"},{"aaguid":"fcb1bcb4-f370-078c-6993-bc24d0ae3fbe","name":"Ledger Nano X FIDO2 Authenticator"}]`
  - `aaguid` (`access-authenticator-device-aaguids-list.response.200.result.aaguid`; string, required) — The Authenticator Attestation GUID (AAGUID) uniquely identifying a FIDO2 authenticator model
    - format: `uuid` · example: `"2fc0579f-8113-47ea-b116-bb5a8db9202a"`
  - `name` (`access-authenticator-device-aaguids-list.response.200.result.name`; string, required) — The human-readable name of the FIDO2 authenticator
    - example: `"YubiKey 5 NFC"`

### 4XX

List authenticator device AAGUIDs response failure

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

- `errors` (`access-authenticator-device-aaguids-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-authenticator-device-aaguids-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-authenticator-device-aaguids-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-authenticator-device-aaguids-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/mfa/authenticator-catalog/methods/list/index.md
