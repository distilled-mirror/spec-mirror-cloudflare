---
title: "Update custom entry"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update custom entry

Path: API Reference › Zero Trust › DLP › Entries › Custom

`PUT /accounts/{account_id}/dlp/entries/custom/{entry_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/entries/custom/{entry_id}`

Updates a DLP custom entry.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-entries-update-custom-entry.path.account_id`; string, required)
- `entry_id` (`dlp-entries-update-custom-entry.path.entry_id`; string, required)
  - format: `uuid`

## Request body

_Required._

Update to be applied to the entry.

- `name` (`dlp-entries-update-custom-entry.name`; string, required)
- `pattern` (`dlp-entries-update-custom-entry.pattern`; object, required)
  - `regex` (`dlp-entries-update-custom-entry.pattern.regex`; string, required)
  - `validation` (`dlp-entries-update-custom-entry.pattern.validation`; string, optional, deprecated)
    - one of `"luhn"`
- `enabled` (`dlp-entries-update-custom-entry.enabled`; boolean, required)
- `description` (`dlp-entries-update-custom-entry.description`; string, optional, nullable)
- `validator_ids` (`dlp-entries-update-custom-entry.validator_ids`; array of string, optional) — Validators this entry should reference, by id, at most 10. Replaces the current set. Optional, unlike the rest of this body: omitting it leaves the current attachments alone, so a client that predates validators cannot detach them by accident. Send `[]` to detach.
  - format: `uuid`

## Example request

```json
{
  "description": "string",
  "name": "string",
  "pattern": {
    "regex": "string",
    "validation": "luhn"
  },
  "validator_ids": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "enabled": true
}
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/entries/custom/$ENTRY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>","pattern":{"regex":"<regex>"},"enabled":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const custom = await client.zeroTrust.dlp.entries.custom.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: 'account_id',
    enabled: true,
    name: 'name',
    pattern: { regex: 'regex' },
  },
);

console.log(custom.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom = client.zero_trust.dlp.entries.custom.update(
    entry_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    enabled=True,
    name="name",
    pattern={
        "regex": "regex"
    },
)
print(custom.id)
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
  custom, err := client.ZeroTrust.DLP.Entries.Custom.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPEntryCustomUpdateParams{
      AccountID: cloudflare.F("account_id"),
      Enabled: cloudflare.F(true),
      Name: cloudflare.F("name"),
      Pattern: cloudflare.F(zero_trust.PatternParam{
        Regex: cloudflare.F("regex"),
      }),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", custom.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_custom_entry" "example_zero_trust_dlp_custom_entry" {
  account_id = "account_id"
  enabled = true
  name = "name"
  pattern = {
    regex = "regex"
    validation = "luhn"
  }
  description = "description"
  profile_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  validator_ids = ["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"]
}

# Import an existing cloudflare_zero_trust_dlp_custom_entry:
# terraform import cloudflare_zero_trust_dlp_custom_entry.example '<account_id>/<entry_id>'
```

## Responses

### 200

Update entry response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "description": "string",
    "enabled": true,
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "pattern": {
      "regex": "string",
      "validation": "luhn"
    },
    "profile_id": "bfcb6779-b1f9-41fc-92d7-88f8bc1d12e8",
    "updated_at": "2019-08-24T14:15:22Z",
    "validator_ids": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ]
  }
}
```

- `errors` (`dlp-entries-update-custom-entry.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-entries-update-custom-entry.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-entries-update-custom-entry.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-entries-update-custom-entry.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-entries-update-custom-entry.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-entries-update-custom-entry.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-entries-update-custom-entry.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-entries-update-custom-entry.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-entries-update-custom-entry.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-entries-update-custom-entry.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-entries-update-custom-entry.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-entries-update-custom-entry.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-entries-update-custom-entry.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-entries-update-custom-entry.response.200.result`; object, optional)
  - `created_at` (`dlp-entries-update-custom-entry.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `enabled` (`dlp-entries-update-custom-entry.response.200.result.enabled`; boolean, required, deprecated)
  - `id` (`dlp-entries-update-custom-entry.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-entries-update-custom-entry.response.200.result.name`; string, required)
  - `pattern` (`dlp-entries-update-custom-entry.response.200.result.pattern`; object, required)
    - `regex` (`dlp-entries-update-custom-entry.response.200.result.pattern.regex`; string, required)
    - `validation` (`dlp-entries-update-custom-entry.response.200.result.pattern.validation`; string, optional, deprecated)
      - one of `"luhn"`
  - `updated_at` (`dlp-entries-update-custom-entry.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`dlp-entries-update-custom-entry.response.200.result.description`; string, optional, nullable)
  - `profile_id` (`dlp-entries-update-custom-entry.response.200.result.profile_id`; string, optional, nullable, deprecated)
    - format: `uuid`
  - `validator_ids` (`dlp-entries-update-custom-entry.response.200.result.validator_ids`; array of string, optional) — Validators this entry references, by id, at most 10. An empty list means the entry references none. Returned by the entry endpoints. Not returned on entries embedded in other responses, such as profiles.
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

- `errors` (`dlp-entries-update-custom-entry.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-entries-update-custom-entry.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-entries-update-custom-entry.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-entries-update-custom-entry.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/entries/custom/methods/update/index.md
