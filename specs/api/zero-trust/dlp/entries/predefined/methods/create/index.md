---
title: "Create predefined entry"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create predefined entry

Path: API Reference › Zero Trust › DLP › Entries › Predefined

`POST /accounts/{account_id}/dlp/entries/predefined`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/entries/predefined`

Predefined entries can't be created, this will update an existing predefined entry.
This is needed for our generated terraform API.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-entries-create-predefined-entry.path.account_id`; string, required)

## Request body

_Required._

This endpoint will update an existing predefined entry. It is not possible to create new predefined entries.

- `enabled` (`dlp-entries-create-predefined-entry.enabled`; boolean, required)
- `entry_id` (`dlp-entries-create-predefined-entry.entry_id`; string, required)
  - format: `uuid`
- `profile_id` (`dlp-entries-create-predefined-entry.profile_id`; string, optional, nullable) — This field is not used as the owning profile. For predefined entries it is already set to a predefined profile.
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
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/entries/predefined \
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

const predefined = await client.zeroTrust.dlp.entries.predefined.create({
  account_id: 'account_id',
  enabled: true,
  entry_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
});

console.log(predefined.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
predefined = client.zero_trust.dlp.entries.predefined.create(
    account_id="account_id",
    enabled=True,
    entry_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
)
print(predefined.id)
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
  predefined, err := client.ZeroTrust.DLP.Entries.Predefined.New(context.TODO(), zero_trust.DLPEntryPredefinedNewParams{
    AccountID: cloudflare.F("account_id"),
    Enabled: cloudflare.F(true),
    EntryID: cloudflare.F("182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", predefined.ID)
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

Create predefined entry response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "confidence": {
      "ai_context_available": true,
      "available": true
    },
    "deprecated": true,
    "enabled": true,
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "profile_id": "bfcb6779-b1f9-41fc-92d7-88f8bc1d12e8",
    "variant": {
      "description": "string",
      "topic_type": "Intent",
      "type": "PromptTopic"
    }
  }
}
```

- `errors` (`dlp-entries-create-predefined-entry.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-entries-create-predefined-entry.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-entries-create-predefined-entry.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-entries-create-predefined-entry.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-entries-create-predefined-entry.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-entries-create-predefined-entry.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-entries-create-predefined-entry.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-entries-create-predefined-entry.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-entries-create-predefined-entry.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-entries-create-predefined-entry.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-entries-create-predefined-entry.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-entries-create-predefined-entry.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-entries-create-predefined-entry.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-entries-create-predefined-entry.response.200.result`; object, optional)
  - `confidence` (`dlp-entries-create-predefined-entry.response.200.result.confidence`; object, required)
    - `ai_context_available` (`dlp-entries-create-predefined-entry.response.200.result.confidence.ai_context_available`; boolean, required) — Indicates whether this entry has AI remote service validation.
    - `available` (`dlp-entries-create-predefined-entry.response.200.result.confidence.available`; boolean, required) — Indicates whether this entry has any form of validation that is not an AI remote service.
  - `enabled` (`dlp-entries-create-predefined-entry.response.200.result.enabled`; boolean, required)
  - `id` (`dlp-entries-create-predefined-entry.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-entries-create-predefined-entry.response.200.result.name`; string, required)
  - `deprecated` (`dlp-entries-create-predefined-entry.response.200.result.deprecated`; boolean, optional) — Whether this entry is deprecated for new use. This is computed from the static catalog and emitted only when true.
  - `profile_id` (`dlp-entries-create-predefined-entry.response.200.result.profile_id`; string, optional, nullable, deprecated)
    - format: `uuid`
  - `variant` (`dlp-entries-create-predefined-entry.response.200.result.variant`; one of, optional)
    - one of the following:
      - `object`
        - `topic_type` (`dlp-entries-create-predefined-entry.response.200.result.variant.1.topic_type`; string, required)
          - one of `"Intent"`, `"Content"`
        - `type` (`dlp-entries-create-predefined-entry.response.200.result.variant.1.type`; string, required)
          - one of `"PromptTopic"`
        - `description` (`dlp-entries-create-predefined-entry.response.200.result.variant.1.description`; string, optional, nullable) — A customer-facing explanation of what this predefined AI prompt topic represents.
      - `object`
        - `type` (`dlp-entries-create-predefined-entry.response.200.result.variant.2.type`; string, required)
          - one of `"General"`
        - `description` (`dlp-entries-create-predefined-entry.response.200.result.variant.2.description`; string, optional, nullable) — A customer-facing explanation of what this predefined entry represents.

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

- `errors` (`dlp-entries-create-predefined-entry.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-entries-create-predefined-entry.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-entries-create-predefined-entry.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-entries-create-predefined-entry.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/entries/predefined/methods/create/index.md
