---
title: "Add tag to Threat Signals article"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add tag to Threat Signals article

Path: API Reference › Cloudforce One › Threat Signals › Articles › Tags

`POST /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/tags`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/tags`

Applies a tag from the account's tag catalog to a Threat Signals article.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleTagAdd.path.account_id`; string, required)
- `article_id` (`rssArticleTagAdd.path.article_id`; string, required) — Threat Signals article UUID
  - format: `uuid`

## Request body

- `tag_id` (`rssArticleTagAdd.tag_id`; string, required) — UUID of a tag from the account's catalog to apply to the article.
  - format: `uuid`

## Example request

```json
{
  "tag_id": "39c8a0b3-fbe8-4801-95bf-e8a0792edf1d"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles tags add <article-id> \
    --tag-id <tag-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles/$ARTICLE_ID/tags \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"tag_id":"<tag_id>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tag = await client.cloudforceOne.threatSignals.articles.tags.create(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id', tag_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e' },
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
tag = client.cloudforce_one.threat_signals.articles.tags.create(
    article_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    tag_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  tag, err := client.CloudforceOne.ThreatSignals.Articles.Tags.New(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    cloudforce_one.ThreatSignalArticleTagNewParams{
      AccountID: cloudflare.F("account_id"),
      TagID: cloudflare.F("182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tag.UUID)
}

```

## Responses

### 201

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

- `errors` (`rssArticleTagAdd.response.201.errors`; array of object, required)
  - `message` (`rssArticleTagAdd.response.201.errors.message`; string, required)
- `messages` (`rssArticleTagAdd.response.201.messages`; array of object, required)
  - `message` (`rssArticleTagAdd.response.201.messages.message`; string, required)
  - `code` (`rssArticleTagAdd.response.201.messages.code`; number, optional)
  - `expected` (`rssArticleTagAdd.response.201.messages.expected`; string, optional)
  - `path` (`rssArticleTagAdd.response.201.messages.path`; array of string, optional)
- `result` (`rssArticleTagAdd.response.201.result`; object, required)
  - `applied_by` (`rssArticleTagAdd.response.201.result.applied_by`; string, required)
    - one of `"ai"`, `"analyst"`, `"system"`
  - `categoryId` (`rssArticleTagAdd.response.201.result.categoryId`; string, required, nullable)
    - format: `uuid`
  - `uuid` (`rssArticleTagAdd.response.201.result.uuid`; string, required)
    - format: `uuid`
  - `value` (`rssArticleTagAdd.response.201.result.value`; string, required)
- `success` (`rssArticleTagAdd.response.201.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/tags/methods/add/index.md
