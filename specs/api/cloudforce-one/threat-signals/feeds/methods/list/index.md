---
title: "List Threat Signals feeds"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Threat Signals feeds

Path: API Reference › Cloudforce One › Threat Signals › Feeds

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds`

Lists the account's Threat Signals feed subscriptions.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssFeedList.path.account_id`; string, required)

## Query parameters

- `page` (`rssFeedList.query.page`; integer, optional) — 1-based page number. Minimum 1; defaults to 1.
  - minimum: `1` · default: `1`
- `per_page` (`rssFeedList.query.per_page`; integer, optional) — Number of feeds per page, from 1 to 100. Defaults to 20.
  - maximum: `100` · minimum: `1` · default: `20`
- `limit` (`rssFeedList.query.limit`; integer, optional) — Optional 1–100 alias for per_page. When provided, limit takes precedence.
  - maximum: `100` · minimum: `1`
- `sort` (`rssFeedList.query.sort`; string, optional) — Sort by created_at, title, category (the category's display name), or url. Prefix the field with - for descending order; defaults to -created_at.
  - pattern: `^-?(created_at|title|category|url)$` · default: `"-created_at"`
- `category` (`rssFeedList.query.category`; string, optional) — Exact feed-category filter, up to 100 characters: a feed's `category_id` from the feed categories list, or the legacy free-form category of an older feed. Omit to include all categories.
  - maxLength: `100`
- `source_type` (`rssFeedList.query.source_type`; string, optional) — Filter by curated or custom feed source. Omit to include both source types.
  - one of `"curated"`, `"custom"`
- `enabled` (`rssFeedList.query.enabled`; boolean, optional) — Filter by enabled state. Accepts true, false, 1, or 0; omit to include enabled and disabled feeds.
- `status` (`rssFeedList.query.status`; string, optional) — Exact stored polling-status filter, such as active or error. Omit to include every status.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals feeds list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/feeds \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const feedListResponse of client.cloudforceOne.threatSignals.feeds.list({
  account_id: 'account_id',
})) {
  console.log(feedListResponse.count);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.cloudforce_one.threat_signals.feeds.list(
    account_id="account_id",
)
page = page.result.items[0]
print(page.count)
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
  page, err := client.CloudforceOne.ThreatSignals.Feeds.List(context.TODO(), cloudforce_one.ThreatSignalFeedListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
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
    "count": 0,
    "custom_feed_count": 0,
    "custom_feed_limit": 0,
    "feeds": [
      {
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
      }
    ],
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `errors` (`rssFeedList.response.200.errors`; array of object, required)
  - `message` (`rssFeedList.response.200.errors.message`; string, required)
- `messages` (`rssFeedList.response.200.messages`; array of object, required)
  - `message` (`rssFeedList.response.200.messages.message`; string, required)
  - `code` (`rssFeedList.response.200.messages.code`; number, optional)
  - `expected` (`rssFeedList.response.200.messages.expected`; string, optional)
  - `path` (`rssFeedList.response.200.messages.path`; array of string, optional)
- `result` (`rssFeedList.response.200.result`; object, required)
  - `count` (`rssFeedList.response.200.result.count`; integer, required) — Number of feeds on this page.
  - `custom_feed_count` (`rssFeedList.response.200.result.custom_feed_count`; integer, required) — The current count of custom feeds for the account.
    - minimum: `0`
  - `custom_feed_limit` (`rssFeedList.response.200.result.custom_feed_limit`; integer, required) — The resolved custom feed limit for the account.
    - minimum: `0`
  - `feeds` (`rssFeedList.response.200.result.feeds`; array of object, required)
    - `articles` (`rssFeedList.response.200.result.feeds.articles`; object, required) — Beta. Article stats of the feed, counted when the feed is read.
      - `last_fetched_at` (`rssFeedList.response.200.result.feeds.articles.last_fetched_at`; string, required, nullable) — When the feed's newest stored article was fetched. Null when it has none.
        - format: `date-time`
      - `total` (`rssFeedList.response.200.result.feeds.articles.total`; integer, required) — Number of the feed's stored articles.
        - minimum: `0`
    - `category_id` (`rssFeedList.response.200.result.feeds.category_id`; string, required, nullable) — Feed category identifier. Null when unset.
    - `category_name` (`rssFeedList.response.200.result.feeds.category_name`; string, required, nullable) — Display name of the feed category. Null when unset or unresolvable.
    - `created_at` (`rssFeedList.response.200.result.feeds.created_at`; string, required)
    - `curated_feed_id` (`rssFeedList.response.200.result.feeds.curated_feed_id`; string, required, nullable) — Curated catalog feed this subscription was created from. Null for custom feeds.
    - `display_name` (`rssFeedList.response.200.result.feeds.display_name`; string, required, nullable)
    - `enabled` (`rssFeedList.response.200.result.feeds.enabled`; boolean, required)
    - `id` (`rssFeedList.response.200.result.feeds.id`; string, required)
      - format: `uuid`
    - `issues` (`rssFeedList.response.200.result.feeds.issues`; array of object, required) — Beta. Problems that affect the feed now. Empty when the last poll succeeded, the feed was not polled yet, or it is disabled.
      - `code` (`rssFeedList.response.200.result.feeds.issues.code`; string, required) — Issue code. Known values: `feed_forbidden`: the feed's site denied access to the feed. `feed_not_found`: the feed URL returns not found or gone. `feed_unreadable`: the response is not a readable RSS or Atom feed, or is too large. `feed_unreachable`: the feed could not be reached (network, timeout, rate limit, redirect or other HTTP error); polling retries automatically. `content_blocked`: the feed polls, but its site blocks Threat Signals from reading its article pages (the newest articles were refused or got a bot-protection challenge). More codes may be added: treat an unknown code as a generic issue.
        - example: `"feed_forbidden"`
      - `message` (`rssFeedList.response.200.result.feeds.issues.message`; string, required) — A general, human-readable description of the issue.
    - `last_polled_at` (`rssFeedList.response.200.result.feeds.last_polled_at`; string, required, nullable)
    - `poll` (`rssFeedList.response.200.result.feeds.poll`; object, required) — Beta. Polling health of the feed.
      - `consecutive_failures` (`rssFeedList.response.200.result.feeds.poll.consecutive_failures`; integer, required) — Failed polls since the last success. 0 after a successful poll.
        - minimum: `0`
      - `last_success_at` (`rssFeedList.response.200.result.feeds.poll.last_success_at`; string, required, nullable) — When a poll of the feed last succeeded. Null when none has.
        - format: `date-time`
    - `poll_interval_s` (`rssFeedList.response.200.result.feeds.poll_interval_s`; integer, required)
    - `source_type` (`rssFeedList.response.200.result.feeds.source_type`; string, required) — `custom` for a feed added by URL, `curated` for a curated catalog feed.
      - example: `"custom"`
    - `status` (`rssFeedList.response.200.result.feeds.status`; string, required) — Polling health: `active`, or `error` after a failed poll.
      - example: `"active"`
    - `subscribed_at` (`rssFeedList.response.200.result.feeds.subscribed_at`; string, required, nullable)
    - `tagging_enabled` (`rssFeedList.response.200.result.feeds.tagging_enabled`; boolean, required) — When enabled, new articles from this feed are tagged automatically by AI. Changes apply to articles processed afterwards.
    - `title` (`rssFeedList.response.200.result.feeds.title`; string, required, nullable)
    - `updated_at` (`rssFeedList.response.200.result.feeds.updated_at`; string, required)
    - `url` (`rssFeedList.response.200.result.feeds.url`; string, required)
  - `page` (`rssFeedList.response.200.result.page`; integer, required)
  - `per_page` (`rssFeedList.response.200.result.per_page`; integer, required)
  - `total_count` (`rssFeedList.response.200.result.total_count`; integer, required)
- `success` (`rssFeedList.response.200.success`; boolean, required)
  - one of `true`

### 503

Service temporarily unavailable (maintenance, overload, or degraded dependencies).

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "expected": "string",
      "message": "string",
      "path": [
        "string"
      ]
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
  "result": {},
  "success": false
}
```

- `errors` (`rssFeedList.response.503.errors`; array of object, required)
  - `message` (`rssFeedList.response.503.errors.message`; string, required)
  - `code` (`rssFeedList.response.503.errors.code`; number, optional)
  - `expected` (`rssFeedList.response.503.errors.expected`; string, optional)
  - `path` (`rssFeedList.response.503.errors.path`; array of string, optional)
- `messages` (`rssFeedList.response.503.messages`; array of object, required)
  - `message` (`rssFeedList.response.503.messages.message`; string, required)
  - `code` (`rssFeedList.response.503.messages.code`; number, optional)
  - `expected` (`rssFeedList.response.503.messages.expected`; string, optional)
  - `path` (`rssFeedList.response.503.messages.path`; array of string, optional)
- `result` (`rssFeedList.response.503.result`; object, required)
- `success` (`rssFeedList.response.503.success`; boolean, required)
  - one of `false`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/feeds/methods/list/index.md
