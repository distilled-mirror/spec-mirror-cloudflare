---
title: "Delete custom prompt topic"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete custom prompt topic

Path: API Reference › Zero Trust › DLP › Custom Prompt Topics

`DELETE /accounts/{account_id}/dlp/custom_prompt_topics/{entry_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/custom_prompt_topics/{entry_id}`

Deletes a DLP custom prompt topic entry.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-custom-prompt-topics-delete.path.account_id`; string, required)
- `entry_id` (`dlp-custom-prompt-topics-delete.path.entry_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust dlp custom-prompt-topics delete <entry-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/custom_prompt_topics/$ENTRY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customPromptTopic = await client.zeroTrust.dlp.customPromptTopics.delete(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(customPromptTopic);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_prompt_topic = client.zero_trust.dlp.custom_prompt_topics.delete(
    entry_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(custom_prompt_topic)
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
  customPromptTopic, err := client.ZeroTrust.DLP.CustomPromptTopics.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPCustomPromptTopicDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customPromptTopic)
}

```

## Responses

### 200

Delete custom prompt topic response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`dlp-custom-prompt-topics-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-custom-prompt-topics-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-custom-prompt-topics-delete.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-custom-prompt-topics-delete.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-custom-prompt-topics-delete.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-custom-prompt-topics-delete.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-custom-prompt-topics-delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-custom-prompt-topics-delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-custom-prompt-topics-delete.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-custom-prompt-topics-delete.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-custom-prompt-topics-delete.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-custom-prompt-topics-delete.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-custom-prompt-topics-delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-custom-prompt-topics-delete.response.200.result`; object, optional, nullable)

### 4XX

Delete custom prompt topic failure response.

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

- `errors` (`dlp-custom-prompt-topics-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-custom-prompt-topics-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-custom-prompt-topics-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-custom-prompt-topics-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/custom-prompt-topics/methods/delete/index.md
