---
title: "Delete predefined profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete predefined profile

Path: API Reference › Zero Trust › DLP › Profiles › Predefined

`DELETE /accounts/{account_id}/dlp/profiles/predefined/{profile_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/profiles/predefined/{profile_id}`

This is a no-op as predefined profiles can't be deleted but is needed for our generated terraform API.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-profiles-delete-predefined-profile.path.account_id`; string, required)
- `profile_id` (`dlp-profiles-delete-predefined-profile.path.profile_id`; string, required)
  - format: `uuid`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/profiles/predefined/$PROFILE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const predefined = await client.zeroTrust.dlp.profiles.predefined.delete(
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
predefined = client.zero_trust.dlp.profiles.predefined.delete(
    profile_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  predefined, err := client.ZeroTrust.DLP.Profiles.Predefined.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPProfilePredefinedDeleteParams{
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
resource "cloudflare_zero_trust_dlp_predefined_profile" "example_zero_trust_dlp_predefined_profile"   {
  profile_id = "e91a2360-da51-4fdf-9711-bcdecd462614"
  account_id = "account_id"
  ocr_enabled = true
  // Entries in this predefined profile we want to enable. Any entries not included will be disabled
  enabled_entries = [
    "56a8c060-01bb-4f89-ba1e-3ad42770a342",
    "7f575e6d-039a-465e-85cf-175bda88d4f2",
    "03ebabfd-ce7e-45ed-8061-65e28f0a6e53",
    "2d9c356d-b5a3-482a-b01e-0363e0de7458",
    "2f3657af-c39b-4899-9a98-22f7d187dd28",
    "753a16f9-f533-4208-a5b8-6319b201e9fb",
    "ebcea2c4-335a-457c-853b-f7ae7cc74e07",
    "3f5c4c83-f34c-4d17-81c7-3028385737b3",
    "d1a84fde-c375-4d3c-8a27-8c4eaa33cf60",
    "6dbe5604-d3a3-4c3e-905c-57985704bea7",
    "55ba2c6c-8ef4-4b2e-9148-e75e8b6ccac1",
    "5b1d5035-8c53-4bc9-a151-404eb32b34b4",
    "acf28d88-2daf-4bc4-aa36-5ac1fac0540a"
  ]
}

# Import an existing cloudflare_zero_trust_dlp_predefined_profile:
# terraform import cloudflare_zero_trust_dlp_predefined_profile.example '<account_id>/<profile_id>'
```

## Responses

### 200

Delete predefined profile response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`dlp-profiles-delete-predefined-profile.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-profiles-delete-predefined-profile.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-profiles-delete-predefined-profile.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-profiles-delete-predefined-profile.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-profiles-delete-predefined-profile.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-profiles-delete-predefined-profile.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-profiles-delete-predefined-profile.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-profiles-delete-predefined-profile.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-profiles-delete-predefined-profile.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-profiles-delete-predefined-profile.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-profiles-delete-predefined-profile.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-profiles-delete-predefined-profile.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-profiles-delete-predefined-profile.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-profiles-delete-predefined-profile.response.200.result`; object, optional, nullable)

### 4XX

Delete predefined profile failure response.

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

- `errors` (`dlp-profiles-delete-predefined-profile.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-profiles-delete-predefined-profile.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-profiles-delete-predefined-profile.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-profiles-delete-predefined-profile.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/profiles/predefined/methods/delete/index.md
