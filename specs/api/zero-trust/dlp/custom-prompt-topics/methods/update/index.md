---
title: "Update custom prompt topic"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update custom prompt topic

Path: API Reference › Zero Trust › DLP › Custom Prompt Topics

`PUT /accounts/{account_id}/dlp/custom_prompt_topics/{entry_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/custom_prompt_topics/{entry_id}`

Updates a DLP custom prompt topic entry.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-custom-prompt-topics-update.path.account_id`; string, required)
- `entry_id` (`dlp-custom-prompt-topics-update.path.entry_id`; string, required)
  - format: `uuid`

## Request body

_Required._

Update to be applied to the custom prompt topic.

- `enabled` (`dlp-custom-prompt-topics-update.enabled`; boolean, required)
- `name` (`dlp-custom-prompt-topics-update.name`; string, required)
- `topic` (`dlp-custom-prompt-topics-update.topic`; string, required)
  - maxLength: `50` · minLength: `2`
- `description` (`dlp-custom-prompt-topics-update.description`; string, optional, nullable)

## Example request

```json
{
  "description": "string",
  "enabled": true,
  "name": "string",
  "topic": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp custom-prompt-topics update <entry-id> \
    --enabled \
    --name <name> \
    --topic <topic>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/custom_prompt_topics/$ENTRY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true,"name":"<name>","topic":"<topic>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customPromptTopic = await client.zeroTrust.dlp.customPromptTopics.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: 'account_id',
    enabled: true,
    name: 'name',
    topic: 'xx',
  },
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
custom_prompt_topic = client.zero_trust.dlp.custom_prompt_topics.update(
    entry_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    enabled=True,
    name="name",
    topic="xx",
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
  customPromptTopic, err := client.ZeroTrust.DLP.CustomPromptTopics.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPCustomPromptTopicUpdateParams{
      AccountID: cloudflare.F("account_id"),
      Enabled: cloudflare.F(true),
      Name: cloudflare.F("name"),
      Topic: cloudflare.F("xx"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customPromptTopic.ID)
}

```

## Responses

### 200

Update custom prompt topic response.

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

- `errors` (`dlp-custom-prompt-topics-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-custom-prompt-topics-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-custom-prompt-topics-update.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-custom-prompt-topics-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-custom-prompt-topics-update.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-custom-prompt-topics-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-custom-prompt-topics-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-custom-prompt-topics-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-custom-prompt-topics-update.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-custom-prompt-topics-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-custom-prompt-topics-update.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-custom-prompt-topics-update.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-custom-prompt-topics-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-custom-prompt-topics-update.response.200.result`; object, optional)
  - `created_at` (`dlp-custom-prompt-topics-update.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `enabled` (`dlp-custom-prompt-topics-update.response.200.result.enabled`; boolean, required, deprecated)
  - `id` (`dlp-custom-prompt-topics-update.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-custom-prompt-topics-update.response.200.result.name`; string, required)
  - `topic` (`dlp-custom-prompt-topics-update.response.200.result.topic`; string, required)
    - maxLength: `50` · minLength: `2`
  - `updated_at` (`dlp-custom-prompt-topics-update.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`dlp-custom-prompt-topics-update.response.200.result.description`; string, optional, nullable)
  - `profile_id` (`dlp-custom-prompt-topics-update.response.200.result.profile_id`; string, optional, nullable, deprecated)
    - format: `uuid`

### 4XX

Update custom prompt topic failure response.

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

- `errors` (`dlp-custom-prompt-topics-update.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-custom-prompt-topics-update.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-custom-prompt-topics-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-custom-prompt-topics-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/custom-prompt-topics/methods/update/index.md
