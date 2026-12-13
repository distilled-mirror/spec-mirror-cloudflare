---
title: "Delete predefined entry"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete predefined entry

Path: API Reference › Zero Trust › DLP › Entries › Predefined

`DELETE /accounts/{account_id}/dlp/entries/predefined/{entry_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/entries/predefined/{entry_id}`

This is a no-op as predefined entires can't be deleted but is needed for our generated terraform API.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-entries-delete-predefined-entry.path.account_id`; string, required)
- `entry_id` (`dlp-entries-delete-predefined-entry.path.entry_id`; string, required)
  - format: `uuid`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/entries/predefined/$ENTRY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const predefined = await client.zeroTrust.dlp.entries.predefined.delete(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(predefined);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
predefined = client.zero_trust.dlp.entries.predefined.delete(
    entry_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(predefined)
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
  predefined, err := client.ZeroTrust.DLP.Entries.Predefined.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPEntryPredefinedDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", predefined)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_predefined_entry" "example_zero_trust_dlp_predefined_entry" {
  account_id = "account_id"
  enabled = true
  entry_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  profile_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}

# Import an existing cloudflare_zero_trust_dlp_predefined_entry:
# terraform import cloudflare_zero_trust_dlp_predefined_entry.example '<account_id>/<entry_id>'
```

## Responses

### 200

Delete predefined entry response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`dlp-entries-delete-predefined-entry.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-entries-delete-predefined-entry.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-entries-delete-predefined-entry.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-entries-delete-predefined-entry.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-entries-delete-predefined-entry.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-entries-delete-predefined-entry.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-entries-delete-predefined-entry.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-entries-delete-predefined-entry.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-entries-delete-predefined-entry.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-entries-delete-predefined-entry.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-entries-delete-predefined-entry.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-entries-delete-predefined-entry.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-entries-delete-predefined-entry.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-entries-delete-predefined-entry.response.200.result`; object, optional, nullable)

### 4XX

Delete entry failure response.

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

- `errors` (`dlp-entries-delete-predefined-entry.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-entries-delete-predefined-entry.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-entries-delete-predefined-entry.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-entries-delete-predefined-entry.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/entries/predefined/methods/delete/index.md
