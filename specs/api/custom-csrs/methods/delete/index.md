---
title: "Delete Custom CSR"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Custom CSR

Path: API Reference › Custom CSRs

`DELETE /{account_or_zone}/{account_or_zone_id}/custom_csrs/{custom_csr_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/custom_csrs/{custom_csr_id}`

Delete a custom Certificate Signing Request (CSR) and its associated private key.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`custom-csrs-for-an-account-delete-custom-csr.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `custom_csr_id` (`custom-csrs-for-an-account-delete-custom-csr.path.custom_csr_id`; string, required) — Custom CSR identifier tag.
  - maxLength: `36` · example: `"7b163417-1d2b-4c84-a38a-2fb7a0cd7752"`
- `account_or_zone_id` (`custom-csrs-for-an-account-delete-custom-csr.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf custom-csrs delete <custom-csr-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/custom_csrs/$CUSTOM_CSR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customCsr = await client.customCsrs.delete('7b163417-1d2b-4c84-a38a-2fb7a0cd7752', {
  account_id: 'account_id',
});

console.log(customCsr.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_csr = client.custom_csrs.delete(
    custom_csr_id="7b163417-1d2b-4c84-a38a-2fb7a0cd7752",
    account_id="account_id",
)
print(custom_csr.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/custom_csrs"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  customCsr, err := client.CustomCsrs.Delete(
    context.TODO(),
    "7b163417-1d2b-4c84-a38a-2fb7a0cd7752",
    custom_csrs.CustomCsrDeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customCsr.ID)
}

```

### Terraform

```terraform
resource "cloudflare_custom_csr" "example_custom_csr" {
  common_name = "example.com"
  country = "US"
  locality = "San Francisco"
  organization = "Cloudflare, Inc."
  sans = ["example.com", "www.example.com"]
  state = "California"
  zone_id = "zone_id"
  description = "CSR for example.com wildcard"
  key_type = "rsa2048"
  name = "My Custom CSR"
  organizational_unit = "Engineering"
}

# Import an existing cloudflare_custom_csr:
# terraform import cloudflare_custom_csr.example '<{accounts|zones}/{account_id|zone_id}>/<custom_csr_id>'
```

## Responses

### 200

Delete Custom CSR response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "7b163417-1d2b-4c84-a38a-2fb7a0cd7752"
  }
}
```

- `errors` (`custom-csrs-for-an-account-delete-custom-csr.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-csrs-for-an-account-delete-custom-csr.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-csrs-for-an-account-delete-custom-csr.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-csrs-for-an-account-delete-custom-csr.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-csrs-for-an-account-delete-custom-csr.response.200.errors.source`; object, optional)
    - `pointer` (`custom-csrs-for-an-account-delete-custom-csr.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-csrs-for-an-account-delete-custom-csr.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-csrs-for-an-account-delete-custom-csr.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-csrs-for-an-account-delete-custom-csr.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-csrs-for-an-account-delete-custom-csr.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-csrs-for-an-account-delete-custom-csr.response.200.messages.source`; object, optional)
    - `pointer` (`custom-csrs-for-an-account-delete-custom-csr.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-csrs-for-an-account-delete-custom-csr.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-csrs-for-an-account-delete-custom-csr.response.200.result`; object, optional)
  - `id` (`custom-csrs-for-an-account-delete-custom-csr.response.200.result.id`; string, optional) — Custom CSR identifier tag.
    - maxLength: `36` · example: `"7b163417-1d2b-4c84-a38a-2fb7a0cd7752"`

### 4XX

Delete Custom CSR response failure.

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

- `errors` (`custom-csrs-for-an-account-delete-custom-csr.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-csrs-for-an-account-delete-custom-csr.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`custom-csrs-for-an-account-delete-custom-csr.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`custom-csrs-for-an-account-delete-custom-csr.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/custom-csrs/methods/delete/index.md
