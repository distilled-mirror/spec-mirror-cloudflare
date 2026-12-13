---
title: "Delete Threat Signals feed"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Threat Signals feed

Path: API Reference › Cloudforce One › Threat Signals › Feeds

`DELETE /accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds/{feed_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds/{feed_id}`

Unsubscribes the account from a Threat Signals feed and deletes its articles.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssFeedDelete.path.account_id`; string, required)
- `feed_id` (`rssFeedDelete.path.feed_id`; string, required) — UUID of the Threat Signals feed
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals feeds delete <feed-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/feeds/$FEED_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const feed = await client.cloudforceOne.threatSignals.feeds.delete(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(feed.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
feed = client.cloudforce_one.threat_signals.feeds.delete(
    feed_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(feed.id)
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
  feed, err := client.CloudforceOne.ThreatSignals.Feeds.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    cloudforce_one.ThreatSignalFeedDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", feed.ID)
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
    "category_id": "string",
    "category_name": "string",
    "created_at": "string",
    "curated_feed_id": "string",
    "display_name": "string",
    "enabled": true,
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "last_polled_at": "string",
    "poll_interval_s": 0,
    "source_type": "custom",
    "status": "active",
    "subscribed_at": "string",
    "tagging_enabled": true,
    "title": "string",
    "updated_at": "string",
    "url": "string"
  },
  "success": true
}
```

- `errors` (`rssFeedDelete.response.200.errors`; array of object, required)
  - `message` (`rssFeedDelete.response.200.errors.message`; string, required)
- `messages` (`rssFeedDelete.response.200.messages`; array of object, required)
  - `message` (`rssFeedDelete.response.200.messages.message`; string, required)
  - `code` (`rssFeedDelete.response.200.messages.code`; number, optional)
  - `expected` (`rssFeedDelete.response.200.messages.expected`; string, optional)
  - `path` (`rssFeedDelete.response.200.messages.path`; array of string, optional)
- `result` (`rssFeedDelete.response.200.result`; object, required)
  - `category_id` (`rssFeedDelete.response.200.result.category_id`; string, required, nullable) — Feed category identifier. Null when unset.
  - `category_name` (`rssFeedDelete.response.200.result.category_name`; string, required, nullable) — Display name of the feed category. Null when unset or unresolvable.
  - `created_at` (`rssFeedDelete.response.200.result.created_at`; string, required)
  - `curated_feed_id` (`rssFeedDelete.response.200.result.curated_feed_id`; string, required, nullable) — Curated catalog feed this subscription was created from. Null for custom feeds.
  - `display_name` (`rssFeedDelete.response.200.result.display_name`; string, required, nullable)
  - `enabled` (`rssFeedDelete.response.200.result.enabled`; boolean, required)
  - `id` (`rssFeedDelete.response.200.result.id`; string, required)
    - format: `uuid`
  - `last_polled_at` (`rssFeedDelete.response.200.result.last_polled_at`; string, required, nullable)
  - `poll_interval_s` (`rssFeedDelete.response.200.result.poll_interval_s`; integer, required)
  - `source_type` (`rssFeedDelete.response.200.result.source_type`; string, required) — `custom` for a feed added by URL, `curated` for a curated catalog feed.
    - example: `"custom"`
  - `status` (`rssFeedDelete.response.200.result.status`; string, required) — Polling health: `active`, or `error` after a failed poll.
    - example: `"active"`
  - `subscribed_at` (`rssFeedDelete.response.200.result.subscribed_at`; string, required, nullable)
  - `tagging_enabled` (`rssFeedDelete.response.200.result.tagging_enabled`; boolean, required) — When enabled, new articles from this feed are tagged automatically by AI. Changes apply to articles processed afterwards.
  - `title` (`rssFeedDelete.response.200.result.title`; string, required, nullable)
  - `updated_at` (`rssFeedDelete.response.200.result.updated_at`; string, required)
  - `url` (`rssFeedDelete.response.200.result.url`; string, required)
- `success` (`rssFeedDelete.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/feeds/methods/delete/index.md
