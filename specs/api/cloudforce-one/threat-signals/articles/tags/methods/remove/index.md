---
title: "Remove tag from Threat Signals article"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Remove tag from Threat Signals article

Path: API Reference › Cloudforce One › Threat Signals › Articles › Tags

`DELETE /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/tags/{tag_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/tags/{tag_id}`

Removes a tag from a Threat Signals article.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleTagRemove.path.account_id`; string, required)
- `article_id` (`rssArticleTagRemove.path.article_id`; string, required) — Threat Signals article UUID
  - format: `uuid`
- `tag_id` (`rssArticleTagRemove.path.tag_id`; string, required) — UUID of a tag from the account's catalog
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles tags remove <tag-id> \
    --article-id <article-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles/$ARTICLE_ID/tags/$TAG_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tag = await client.cloudforceOne.threatSignals.articles.tags.delete(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id', article_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e' },
);

console.log(tag.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tag = client.cloudforce_one.threat_signals.articles.tags.delete(
    tag_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    article_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
)
print(tag.uuid)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  tag, err := client.CloudforceOne.ThreatSignals.Articles.Tags.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    cloudforce_one.ThreatSignalArticleTagDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tag.UUID)
}

```

## Responses

### 200

Threat Signals response.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "expected": "string",
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "result": {
    "applied_by": "ai",
    "categoryId": "337f5e5d-288b-40d5-be14-901cc3acacc0",
    "uuid": "095be615-a8ad-4c33-8e9c-c7612fbf6c9f",
    "value": "string"
  },
  "success": true
}
```

- `errors` (`rssArticleTagRemove.response.200.errors`; array of object, required)
  - `message` (`rssArticleTagRemove.response.200.errors.message`; string, required)
- `messages` (`rssArticleTagRemove.response.200.messages`; array of object, required)
  - `message` (`rssArticleTagRemove.response.200.messages.message`; string, required)
  - `code` (`rssArticleTagRemove.response.200.messages.code`; number, optional)
  - `expected` (`rssArticleTagRemove.response.200.messages.expected`; string, optional)
  - `path` (`rssArticleTagRemove.response.200.messages.path`; array of string, optional)
- `result` (`rssArticleTagRemove.response.200.result`; object, required)
  - `applied_by` (`rssArticleTagRemove.response.200.result.applied_by`; string, required)
    - one of `"ai"`, `"analyst"`, `"system"`
  - `categoryId` (`rssArticleTagRemove.response.200.result.categoryId`; string, required, nullable)
    - format: `uuid`
  - `uuid` (`rssArticleTagRemove.response.200.result.uuid`; string, required)
    - format: `uuid`
  - `value` (`rssArticleTagRemove.response.200.result.value`; string, required)
- `success` (`rssArticleTagRemove.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/tags/methods/remove/index.md
