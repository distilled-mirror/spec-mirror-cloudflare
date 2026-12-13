---
title: "Delete custom profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete custom profile

Path: API Reference › Zero Trust › DLP › Profiles › Custom

`DELETE /accounts/{account_id}/dlp/profiles/custom/{profile_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/profiles/custom/{profile_id}`

Deletes a DLP custom profile.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-profiles-delete-custom-profile.path.account_id`; string, required)
- `profile_id` (`dlp-profiles-delete-custom-profile.path.profile_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust dlp profiles custom delete <profile-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/profiles/custom/$PROFILE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const custom = await client.zeroTrust.dlp.profiles.custom.delete(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(custom);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom = client.zero_trust.dlp.profiles.custom.delete(
    profile_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(custom)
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
  custom, err := client.ZeroTrust.DLP.Profiles.Custom.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPProfileCustomDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", custom)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_custom_profile" "example_zero_trust_dlp_custom_profile" {
  account_id = "account_id"
  name = "name"
  ai_context_enabled = true
  allowed_match_count = 5
  confidence_threshold = "confidence_threshold"
  context_awareness = {
    enabled = true
    skip = {
      files = true
    }
  }
  data_classes = ["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"]
  data_tags = ["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"]
  description = "description"
  ocr_enabled = true
  sensitivity_levels = [{
    group_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
    level_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  }]
  shared_entries = [{
    enabled = true
    entry_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  }]
}

# Import an existing cloudflare_zero_trust_dlp_custom_profile:
# terraform import cloudflare_zero_trust_dlp_custom_profile.example '<account_id>/<profile_id>'
```

## Responses

### 200

Delete custom profile response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`dlp-profiles-delete-custom-profile.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-profiles-delete-custom-profile.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-profiles-delete-custom-profile.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-profiles-delete-custom-profile.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-profiles-delete-custom-profile.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-profiles-delete-custom-profile.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-profiles-delete-custom-profile.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-profiles-delete-custom-profile.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-profiles-delete-custom-profile.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-profiles-delete-custom-profile.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-profiles-delete-custom-profile.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-profiles-delete-custom-profile.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-profiles-delete-custom-profile.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-profiles-delete-custom-profile.response.200.result`; object, optional, nullable)

### 4XX

Delete custom profile failure response.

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

- `errors` (`dlp-profiles-delete-custom-profile.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-profiles-delete-custom-profile.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-profiles-delete-custom-profile.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-profiles-delete-custom-profile.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/profiles/custom/methods/delete/index.md
