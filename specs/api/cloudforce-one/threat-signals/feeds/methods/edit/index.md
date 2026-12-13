---
title: "Update Threat Signals feed"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Threat Signals feed

Path: API Reference › Cloudforce One › Threat Signals › Feeds

`PATCH /accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds/{feed_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds/{feed_id}`

Updates a Threat Signals feed subscription.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssFeedUpdate.path.account_id`; string, required)
- `feed_id` (`rssFeedUpdate.path.feed_id`; string, required) — UUID of the Threat Signals feed
  - format: `uuid`

## Request body

- `category_id` (`rssFeedUpdate.category_id`; string, optional, nullable) — One of the predefined Threat Signals feed categories; see GET /:account_id/v2/threat-signals/categories.
  - one of `"b12a0fd6-f7b9-5393-9ef3-f888d506c550"`, `"d5b70eaa-626f-5761-b55b-6d9590df49fb"`, `"3b572d2b-890d-5286-9433-f18c85079030"`, `"17f90d3b-37d3-5241-8ad4-7d6abbc2006c"`, `"c68f28e9-7e8f-5d4b-853b-f3076893a9ee"`, `"bb0e4a94-38ab-5c14-80a7-28cee9f4b139"`, `"b1ef66d9-a73c-58dc-b269-22d34dfd11f4"`, `"ab02a976-0a20-5c76-a553-7f6325afacfe"`
- `display_name` (`rssFeedUpdate.display_name`; string, optional, nullable) — Override the feed's display name. Null clears it; omit to keep existing or derived value.
  - maxLength: `255`
- `enabled` (`rssFeedUpdate.enabled`; boolean, optional) — Whether to actively poll the feed. Omit to keep current value.
- `poll_interval_s` (`rssFeedUpdate.poll_interval_s`; integer, optional) — New polling interval in seconds (60-86400). Omit to keep current value.
  - maximum: `86400` · minimum: `60`
- `tagging_enabled` (`rssFeedUpdate.tagging_enabled`; boolean, optional) — When enabled, new articles from this feed are tagged automatically by AI. Changes apply to articles processed afterwards. Omit to keep current value.
- `title` (`rssFeedUpdate.title`; string, optional, nullable) — Override the feed's title. Null clears it; omit to keep existing or derived value.
  - maxLength: `255`

## Example request

```json
{
  "category_id": "b12a0fd6-f7b9-5393-9ef3-f888d506c550",
  "display_name": "string",
  "enabled": true,
  "poll_interval_s": 60,
  "tagging_enabled": true,
  "title": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals feeds edit <feed-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/feeds/$FEED_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cloudforceOne.threatSignals.feeds.edit(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cloudforce_one.threat_signals.feeds.edit(
    feed_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(response.id)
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
  response, err := client.CloudforceOne.ThreatSignals.Feeds.Edit(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    cloudforce_one.ThreatSignalFeedEditParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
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
    "articles": {
      "last_fetched_at": "2019-08-24T14:15:22Z",
      "total": 0
    },
    "category_id": "string",
    "category_name": "string",
    "created_at": "string",
    "curated_feed_id": "string",
    "display_name": "string",
    "enabled": true,
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "issues": [
      {
        "code": "feed_forbidden",
        "message": "string"
      }
    ],
    "last_polled_at": "string",
    "poll": {
      "consecutive_failures": 0,
      "last_success_at": "2019-08-24T14:15:22Z"
    },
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

- `errors` (`rssFeedUpdate.response.200.errors`; array of object, required)
  - `message` (`rssFeedUpdate.response.200.errors.message`; string, required)
- `messages` (`rssFeedUpdate.response.200.messages`; array of object, required)
  - `message` (`rssFeedUpdate.response.200.messages.message`; string, required)
  - `code` (`rssFeedUpdate.response.200.messages.code`; number, optional)
  - `expected` (`rssFeedUpdate.response.200.messages.expected`; string, optional)
  - `path` (`rssFeedUpdate.response.200.messages.path`; array of string, optional)
- `result` (`rssFeedUpdate.response.200.result`; object, required)
  - `articles` (`rssFeedUpdate.response.200.result.articles`; object, required) — Beta. Article stats of the feed, counted when the feed is read.
    - `last_fetched_at` (`rssFeedUpdate.response.200.result.articles.last_fetched_at`; string, required, nullable) — When the feed's newest stored article was fetched. Null when it has none.
      - format: `date-time`
    - `total` (`rssFeedUpdate.response.200.result.articles.total`; integer, required) — Number of the feed's stored articles.
      - minimum: `0`
  - `category_id` (`rssFeedUpdate.response.200.result.category_id`; string, required, nullable) — Feed category identifier. Null when unset.
  - `category_name` (`rssFeedUpdate.response.200.result.category_name`; string, required, nullable) — Display name of the feed category. Null when unset or unresolvable.
  - `created_at` (`rssFeedUpdate.response.200.result.created_at`; string, required)
  - `curated_feed_id` (`rssFeedUpdate.response.200.result.curated_feed_id`; string, required, nullable) — Curated catalog feed this subscription was created from. Null for custom feeds.
  - `display_name` (`rssFeedUpdate.response.200.result.display_name`; string, required, nullable)
  - `enabled` (`rssFeedUpdate.response.200.result.enabled`; boolean, required)
  - `id` (`rssFeedUpdate.response.200.result.id`; string, required)
    - format: `uuid`
  - `issues` (`rssFeedUpdate.response.200.result.issues`; array of object, required) — Beta. Problems that affect the feed now. Empty when the last poll succeeded, the feed was not polled yet, or it is disabled.
    - `code` (`rssFeedUpdate.response.200.result.issues.code`; string, required) — Issue code. Known values: `feed_forbidden`: the feed's site denied access to the feed. `feed_not_found`: the feed URL returns not found or gone. `feed_unreadable`: the response is not a readable RSS or Atom feed, or is too large. `feed_unreachable`: the feed could not be reached (network, timeout, rate limit, redirect or other HTTP error); polling retries automatically. `content_blocked`: the feed polls, but its site blocks Threat Signals from reading its article pages (the newest articles were refused or got a bot-protection challenge). More codes may be added: treat an unknown code as a generic issue.
      - example: `"feed_forbidden"`
    - `message` (`rssFeedUpdate.response.200.result.issues.message`; string, required) — A general, human-readable description of the issue.
  - `last_polled_at` (`rssFeedUpdate.response.200.result.last_polled_at`; string, required, nullable)
  - `poll` (`rssFeedUpdate.response.200.result.poll`; object, required) — Beta. Polling health of the feed.
    - `consecutive_failures` (`rssFeedUpdate.response.200.result.poll.consecutive_failures`; integer, required) — Failed polls since the last success. 0 after a successful poll.
      - minimum: `0`
    - `last_success_at` (`rssFeedUpdate.response.200.result.poll.last_success_at`; string, required, nullable) — When a poll of the feed last succeeded. Null when none has.
      - format: `date-time`
  - `poll_interval_s` (`rssFeedUpdate.response.200.result.poll_interval_s`; integer, required)
  - `source_type` (`rssFeedUpdate.response.200.result.source_type`; string, required) — `custom` for a feed added by URL, `curated` for a curated catalog feed.
    - example: `"custom"`
  - `status` (`rssFeedUpdate.response.200.result.status`; string, required) — Polling health: `active`, or `error` after a failed poll.
    - example: `"active"`
  - `subscribed_at` (`rssFeedUpdate.response.200.result.subscribed_at`; string, required, nullable)
  - `tagging_enabled` (`rssFeedUpdate.response.200.result.tagging_enabled`; boolean, required) — When enabled, new articles from this feed are tagged automatically by AI. Changes apply to articles processed afterwards.
  - `title` (`rssFeedUpdate.response.200.result.title`; string, required, nullable)
  - `updated_at` (`rssFeedUpdate.response.200.result.updated_at`; string, required)
  - `url` (`rssFeedUpdate.response.200.result.url`; string, required)
- `success` (`rssFeedUpdate.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/feeds/methods/edit/index.md
