---
title: "Get custom prompt topic"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get custom prompt topic

Path: API Reference › Zero Trust › DLP › Custom Prompt Topics

`GET /accounts/{account_id}/dlp/custom_prompt_topics/{entry_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/custom_prompt_topics/{entry_id}`

Fetches a DLP custom prompt topic entry by ID.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-custom-prompt-topics-get.path.account_id`; string, required)
- `entry_id` (`dlp-custom-prompt-topics-get.path.entry_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust dlp custom-prompt-topics get <entry-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/custom_prompt_topics/$ENTRY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customPromptTopic = await client.zeroTrust.dlp.customPromptTopics.get(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(customPromptTopic.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_prompt_topic = client.zero_trust.dlp.custom_prompt_topics.get(
    entry_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(custom_prompt_topic.id)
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
  customPromptTopic, err := client.ZeroTrust.DLP.CustomPromptTopics.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPCustomPromptTopicGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customPromptTopic.ID)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_dlp_custom_prompt_topic" "example_zero_trust_dlp_custom_prompt_topic" {
  account_id = "account_id"
  entry_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}
```

## Responses

### 200

Get custom prompt topic response.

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
    "profile_id": "bfcb6779-b1f9-41fc-92d7-88f8bc1d12e8",
    "topic": "string",
    "updated_at": "2019-08-24T14:15:22Z"
  }
}
```

- `errors` (`dlp-custom-prompt-topics-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-custom-prompt-topics-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-custom-prompt-topics-get.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-custom-prompt-topics-get.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-custom-prompt-topics-get.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-custom-prompt-topics-get.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-custom-prompt-topics-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-custom-prompt-topics-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-custom-prompt-topics-get.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-custom-prompt-topics-get.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-custom-prompt-topics-get.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-custom-prompt-topics-get.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-custom-prompt-topics-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-custom-prompt-topics-get.response.200.result`; object, optional)
  - `created_at` (`dlp-custom-prompt-topics-get.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `enabled` (`dlp-custom-prompt-topics-get.response.200.result.enabled`; boolean, required, deprecated)
  - `id` (`dlp-custom-prompt-topics-get.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-custom-prompt-topics-get.response.200.result.name`; string, required)
  - `topic` (`dlp-custom-prompt-topics-get.response.200.result.topic`; string, required)
    - maxLength: `50` · minLength: `2`
  - `updated_at` (`dlp-custom-prompt-topics-get.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`dlp-custom-prompt-topics-get.response.200.result.description`; string, optional, nullable)
  - `profile_id` (`dlp-custom-prompt-topics-get.response.200.result.profile_id`; string, optional, nullable, deprecated)
    - format: `uuid`

### 4XX

Get custom prompt topic failure response.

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

- `errors` (`dlp-custom-prompt-topics-get.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-custom-prompt-topics-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-custom-prompt-topics-get.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-custom-prompt-topics-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/custom-prompt-topics/methods/get/index.md
