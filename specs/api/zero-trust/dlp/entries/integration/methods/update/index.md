---
title: "Update integration entry"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update integration entry

Path: API Reference › Zero Trust › DLP › Entries › Integration

`PUT /accounts/{account_id}/dlp/entries/integration/{entry_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/entries/integration/{entry_id}`

Updates a DLP entry.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-entries-update-integration-entry.path.account_id`; string, required)
- `entry_id` (`dlp-entries-update-integration-entry.path.entry_id`; string, required)
  - format: `uuid`

## Request body

_Required._

Enable or disable integration entry in owning profile.

- `enabled` (`dlp-entries-update-integration-entry.enabled`; boolean, required)

## Example request

```json
{
  "enabled": true
}
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/entries/integration/$ENTRY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const integration = await client.zeroTrust.dlp.entries.integration.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id', enabled: true },
);

console.log(integration.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
integration = client.zero_trust.dlp.entries.integration.update(
    entry_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    enabled=True,
)
print(integration.id)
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
  integration, err := client.ZeroTrust.DLP.Entries.Integration.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPEntryIntegrationUpdateParams{
      AccountID: cloudflare.F("account_id"),
      Enabled: cloudflare.F(true),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", integration.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_integration_entry" "example_zero_trust_dlp_integration_entry" {
  account_id = "account_id"
  enabled = true
  entry_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  profile_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}

# Import an existing cloudflare_zero_trust_dlp_integration_entry:
# terraform import cloudflare_zero_trust_dlp_integration_entry.example '<account_id>/<entry_id>'
```

## Responses

### 200

Update integration entry response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "enabled": true,
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "profile_id": "bfcb6779-b1f9-41fc-92d7-88f8bc1d12e8",
    "updated_at": "2019-08-24T14:15:22Z"
  }
}
```

- `errors` (`dlp-entries-update-integration-entry.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-entries-update-integration-entry.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-entries-update-integration-entry.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-entries-update-integration-entry.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-entries-update-integration-entry.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-entries-update-integration-entry.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-entries-update-integration-entry.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-entries-update-integration-entry.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-entries-update-integration-entry.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-entries-update-integration-entry.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-entries-update-integration-entry.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-entries-update-integration-entry.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-entries-update-integration-entry.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-entries-update-integration-entry.response.200.result`; object, optional)
  - `created_at` (`dlp-entries-update-integration-entry.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `enabled` (`dlp-entries-update-integration-entry.response.200.result.enabled`; boolean, required)
  - `id` (`dlp-entries-update-integration-entry.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-entries-update-integration-entry.response.200.result.name`; string, required)
  - `updated_at` (`dlp-entries-update-integration-entry.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `profile_id` (`dlp-entries-update-integration-entry.response.200.result.profile_id`; string, optional, nullable)
    - format: `uuid`

### 4XX

Update entry failure response.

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

- `errors` (`dlp-entries-update-integration-entry.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-entries-update-integration-entry.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-entries-update-integration-entry.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-entries-update-integration-entry.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/entries/integration/methods/update/index.md
