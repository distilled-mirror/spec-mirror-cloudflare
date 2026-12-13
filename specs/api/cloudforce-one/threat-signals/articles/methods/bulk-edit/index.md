---
title: "Bulk update Threat Signals article read status"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Bulk update Threat Signals article read status

Path: API Reference › Cloudforce One › Threat Signals › Articles

`PATCH /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles`

Marks up to 50 Threat Signals articles as read or unread.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleBulkMarkRead.path.account_id`; string, required)

## Request body

- `article_ids` (`rssArticleBulkMarkRead.article_ids`; array of string, required) — Array of article UUIDs to mark (1-50).
  - format: `uuid`
- `read` (`rssArticleBulkMarkRead.read`; boolean, required) — True to mark read, false to mark unread.

## Example request

```json
{
  "article_ids": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "read": true
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles bulk-edit \
    --article-ids <article-ids> \
    --read
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"article_ids":["<value>"],"read":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cloudforceOne.threatSignals.articles.bulkEdit({
  account_id: 'account_id',
  article_ids: ['182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e'],
  read: true,
});

console.log(response.updated_count);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cloudforce_one.threat_signals.articles.bulk_edit(
    account_id="account_id",
    article_ids=["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"],
    read=True,
)
print(response.updated_count)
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
  response, err := client.CloudforceOne.ThreatSignals.Articles.BulkEdit(context.TODO(), cloudforce_one.ThreatSignalArticleBulkEditParams{
    AccountID: cloudflare.F("account_id"),
    ArticleIDs: cloudflare.F([]string{"182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"}),
    Read: cloudflare.F(true),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.UpdatedCount)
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
    "updated_count": 0
  },
  "success": true
}
```

- `errors` (`rssArticleBulkMarkRead.response.200.errors`; array of object, required)
  - `message` (`rssArticleBulkMarkRead.response.200.errors.message`; string, required)
- `messages` (`rssArticleBulkMarkRead.response.200.messages`; array of object, required)
  - `message` (`rssArticleBulkMarkRead.response.200.messages.message`; string, required)
  - `code` (`rssArticleBulkMarkRead.response.200.messages.code`; number, optional)
  - `expected` (`rssArticleBulkMarkRead.response.200.messages.expected`; string, optional)
  - `path` (`rssArticleBulkMarkRead.response.200.messages.path`; array of string, optional)
- `result` (`rssArticleBulkMarkRead.response.200.result`; object, required)
  - `updated_count` (`rssArticleBulkMarkRead.response.200.result.updated_count`; number, required)
- `success` (`rssArticleBulkMarkRead.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/methods/bulk-edit/index.md
