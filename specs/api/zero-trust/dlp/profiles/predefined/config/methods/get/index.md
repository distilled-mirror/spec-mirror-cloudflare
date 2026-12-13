---
title: "Get predefined profile config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get predefined profile config

Path: API Reference › Zero Trust › DLP › Profiles › Predefined › Config

`GET /accounts/{account_id}/dlp/profiles/predefined/{profile_id}/config`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/profiles/predefined/{profile_id}/config`

This is similar to `get_predefined` but only returns entries that are enabled.
This is needed for our terraform API
Fetches a predefined DLP profile by id.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-profiles-get-predefined-profile-config.path.account_id`; string, required)
- `profile_id` (`dlp-profiles-get-predefined-profile-config.path.profile_id`; string, required)
  - format: `uuid`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/profiles/predefined/$PROFILE_ID/config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const predefinedProfile = await client.zeroTrust.dlp.profiles.predefined.get(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(predefinedProfile.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
predefined_profile = client.zero_trust.dlp.profiles.predefined.get(
    profile_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(predefined_profile.id)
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
  predefinedProfile, err := client.ZeroTrust.DLP.Profiles.Predefined.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPProfilePredefinedGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", predefinedProfile.ID)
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

data "cloudflare_zero_trust_dlp_predefined_profile" "example_zero_trust_dlp_predefined_profile" {
  account_id = "account_id"
  profile_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}
```

## Responses

### 200

Predefined profile response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "ai_context_enabled": false,
    "allowed_match_count": 0,
    "confidence_threshold": "low",
    "enabled_entries": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "entries": [
      {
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
        ],
        "type": "custom"
      }
    ],
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "ocr_enabled": false,
    "open_access": true
  }
}
```

- `errors` (`dlp-profiles-get-predefined-profile-config.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-profiles-get-predefined-profile-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-profiles-get-predefined-profile-config.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-profiles-get-predefined-profile-config.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-profiles-get-predefined-profile-config.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-profiles-get-predefined-profile-config.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-profiles-get-predefined-profile-config.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-profiles-get-predefined-profile-config.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-profiles-get-predefined-profile-config.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-profiles-get-predefined-profile-config.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-profiles-get-predefined-profile-config.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-profiles-get-predefined-profile-config.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-profiles-get-predefined-profile-config.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-profiles-get-predefined-profile-config.response.200.result`; object, optional)
  - `allowed_match_count` (`dlp-profiles-get-predefined-profile-config.response.200.result.allowed_match_count`; integer, required)
    - format: `int32`
  - `confidence_threshold` (`dlp-profiles-get-predefined-profile-config.response.200.result.confidence_threshold`; string, required, nullable)
    - default: `"low"`
  - `enabled_entries` (`dlp-profiles-get-predefined-profile-config.response.200.result.enabled_entries`; array of string, required) — Entries to enable for this predefined profile. Any entries not provided will be disabled.
    - format: `uuid`
  - `entries` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries`; array of dlp\_Entry, required, deprecated) — This field has been deprecated for `enabled_entries`.
    - every option has:
      - `id` (`<option>.id`; string, required)
        - format: `uuid`
      - `name` (`<option>.name`; string, required)
    - one of the following, each adding:
      - `Custom Entry` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.1`)
        - `created_at` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.1.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.1.enabled`; boolean, required, deprecated)
        - `pattern` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.1.pattern`; object, required)
          - `regex` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.1.pattern.regex`; string, required)
          - `validation` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.1.pattern.validation`; string, optional, deprecated)
            - one of `"luhn"`
        - `updated_at` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.1.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.1.type`; string, required)
          - one of `"custom"`
        - `description` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.1.description`; string, optional, nullable)
        - `profile_id` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.1.profile_id`; string, optional, nullable, deprecated)
          - format: `uuid`
        - `validator_ids` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.1.validator_ids`; array of string, optional) — Validators this entry references, by id, at most 10. An empty list means the entry references none. Returned by the entry endpoints. Not returned on entries embedded in other responses, such as profiles.
          - format: `uuid`
      - `Custom Prompt Topic Entry` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.2`)
        - `created_at` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.2.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.2.enabled`; boolean, required, deprecated)
        - `updated_at` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.2.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.2.type`; string, required)
          - one of `"custom_prompt_topic"`
        - `description` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.2.description`; string, optional, nullable) — The optional description of the custom prompt topic entry.
      - `Predefined Entry` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.3`)
        - `confidence` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.3.confidence`; object, required)
          - `ai_context_available` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.3.confidence.ai_context_available`; boolean, required) — Indicates whether this entry has AI remote service validation.
          - `available` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.3.confidence.available`; boolean, required) — Indicates whether this entry has any form of validation that is not an AI remote service.
        - `enabled` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.3.enabled`; boolean, required)
        - `type` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.3.type`; string, required)
          - one of `"predefined"`
        - `deprecated` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.3.deprecated`; boolean, optional) — Whether this entry is deprecated for new use. This is computed from the static catalog and emitted only when true.
        - `profile_id` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.3.profile_id`; string, optional, nullable, deprecated)
          - format: `uuid`
        - `variant` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.3.variant`; one of, optional)
          - one of the following:
            - `object`
              - `topic_type` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.3.variant.1.topic_type`; string, required)
                - one of `"Intent"`, `"Content"`
              - `type` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.3.variant.1.type`; string, required)
                - one of `"PromptTopic"`
              - `description` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.3.variant.1.description`; string, optional, nullable) — A customer-facing explanation of what this predefined AI prompt topic represents.
            - `object`
              - `type` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.3.variant.2.type`; string, required)
                - one of `"General"`
              - `description` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.3.variant.2.description`; string, optional, nullable) — A customer-facing explanation of what this predefined entry represents.
      - `Integration Entry` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.4`)
        - `created_at` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.4.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.4.enabled`; boolean, required)
        - `updated_at` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.4.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.4.type`; string, required)
          - one of `"integration"`
        - `profile_id` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.4.profile_id`; string, optional, nullable)
          - format: `uuid`
      - `Exact Data Entry` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.5`)
        - `case_sensitive` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.5.case_sensitive`; boolean, required) — Only applies to custom word lists. Determines if the words should be matched in a case-sensitive manner Cannot be set to false if secret is true
        - `created_at` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.5.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.5.enabled`; boolean, required)
        - `secret` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.5.secret`; boolean, required)
        - `updated_at` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.5.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.5.type`; string, required)
          - one of `"exact_data"`
        - `description` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.5.description`; string, optional, nullable) — The optional description of the exact data entry.
      - `Document Fingerprint Entry` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.6`)
        - `created_at` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.6.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.6.enabled`; boolean, required)
        - `updated_at` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.6.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.6.type`; string, required)
          - one of `"document_fingerprint"`
        - `description` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.6.description`; string, optional, nullable) — The optional description of the document fingerprint entry.
      - `Word List Entry` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.7`)
        - `created_at` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.7.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.7.enabled`; boolean, required)
        - `updated_at` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.7.updated_at`; string, required)
          - format: `date-time`
        - `word_list` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.7.word_list`; array of string, required)
        - `type` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.7.type`; string, required)
          - one of `"word_list"`
        - `profile_id` (`dlp-profiles-get-predefined-profile-config.response.200.result.entries.7.profile_id`; string, optional, nullable)
          - format: `uuid`
  - `id` (`dlp-profiles-get-predefined-profile-config.response.200.result.id`; string, required) — The id of the predefined profile (uuid).
    - format: `uuid`
  - `name` (`dlp-profiles-get-predefined-profile-config.response.200.result.name`; string, required) — The name of the predefined profile.
  - `ai_context_enabled` (`dlp-profiles-get-predefined-profile-config.response.200.result.ai_context_enabled`; boolean, optional)
    - default: `false`
  - `ocr_enabled` (`dlp-profiles-get-predefined-profile-config.response.200.result.ocr_enabled`; boolean, optional)
    - default: `false`
  - `open_access` (`dlp-profiles-get-predefined-profile-config.response.200.result.open_access`; boolean, optional) — Whether this profile can be accessed by anyone.

### 4XX

Predefined profile failure response.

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

- `errors` (`dlp-profiles-get-predefined-profile-config.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-profiles-get-predefined-profile-config.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-profiles-get-predefined-profile-config.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-profiles-get-predefined-profile-config.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/profiles/predefined/config/methods/get/index.md
