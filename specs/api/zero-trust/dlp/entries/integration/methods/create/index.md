---
title: "Create integration entry"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create integration entry

Path: API Reference › Zero Trust › DLP › Entries › Integration

`POST /accounts/{account_id}/dlp/entries/integration`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/entries/integration`

Integration entries can't be created, this will update an existing integration entry.
This is needed for our generated terraform API.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-entries-create-integration-entry.path.account_id`; string, required)

## Request body

_Required._

This endpoint will update an existing integration entry. It is not possible to create new integration entries.

- `enabled` (`dlp-entries-create-integration-entry.enabled`; boolean, required)
- `entry_id` (`dlp-entries-create-integration-entry.entry_id`; string, required)
  - format: `uuid`
- `profile_id` (`dlp-entries-create-integration-entry.profile_id`; string, optional, nullable) — This field is not used as the owning profile. For predefined entries it is already set to a predefined profile.
  - format: `uuid`

## Example request

```json
{
  "enabled": true,
  "entry_id": "31513983-613b-4481-b270-ae929f358bae",
  "profile_id": "bfcb6779-b1f9-41fc-92d7-88f8bc1d12e8"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/entries/integration \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true,"entry_id":"<entry_id>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const integration = await client.zeroTrust.dlp.entries.integration.create({
  account_id: 'account_id',
  enabled: true,
  entry_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
});

console.log(integration.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
integration = client.zero_trust.dlp.entries.integration.create(
    account_id="account_id",
    enabled=True,
    entry_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  integration, err := client.ZeroTrust.DLP.Entries.Integration.New(context.TODO(), zero_trust.DLPEntryIntegrationNewParams{
    AccountID: cloudflare.F("account_id"),
    Enabled: cloudflare.F(true),
    EntryID: cloudflare.F("182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"),
  })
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

Create integration entry response.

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

- `errors` (`dlp-entries-create-integration-entry.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-entries-create-integration-entry.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-entries-create-integration-entry.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-entries-create-integration-entry.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-entries-create-integration-entry.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-entries-create-integration-entry.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-entries-create-integration-entry.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-entries-create-integration-entry.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-entries-create-integration-entry.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-entries-create-integration-entry.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-entries-create-integration-entry.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-entries-create-integration-entry.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-entries-create-integration-entry.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-entries-create-integration-entry.response.200.result`; object, optional)
  - `created_at` (`dlp-entries-create-integration-entry.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `enabled` (`dlp-entries-create-integration-entry.response.200.result.enabled`; boolean, required)
  - `id` (`dlp-entries-create-integration-entry.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-entries-create-integration-entry.response.200.result.name`; string, required)
  - `updated_at` (`dlp-entries-create-integration-entry.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `profile_id` (`dlp-entries-create-integration-entry.response.200.result.profile_id`; string, optional, nullable)
    - format: `uuid`

### 4XX

Create entry failure response.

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

- `errors` (`dlp-entries-create-integration-entry.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-entries-create-integration-entry.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-entries-create-integration-entry.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-entries-create-integration-entry.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/entries/integration/methods/create/index.md
