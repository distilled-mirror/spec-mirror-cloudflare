---
title: "Create Threat Signals feed"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Threat Signals feed

Path: API Reference › Cloudforce One › Threat Signals › Feeds

`POST /accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds`

Subscribes the account to a custom or curated Threat Signals feed. Adding a custom feed when the account is at its custom-feed limit returns 403 with `errors[0].reason` `threat_signals_feed_limit`, and `errors[0].custom_feed_limit` and `errors[0].custom_feed_count` give the limit and current count. Curated feeds are not subject to this limit.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssFeedCreate.path.account_id`; string, required)

## Request body

- `category_id` (`rssFeedCreate.category_id`; string, optional, nullable) — One of the predefined Threat Signals feed categories; see GET /:account_id/v2/threat-signals/categories.
  - one of `"b12a0fd6-f7b9-5393-9ef3-f888d506c550"`, `"d5b70eaa-626f-5761-b55b-6d9590df49fb"`, `"3b572d2b-890d-5286-9433-f18c85079030"`, `"17f90d3b-37d3-5241-8ad4-7d6abbc2006c"`, `"c68f28e9-7e8f-5d4b-853b-f3076893a9ee"`, `"bb0e4a94-38ab-5c14-80a7-28cee9f4b139"`, `"b1ef66d9-a73c-58dc-b269-22d34dfd11f4"`, `"ab02a976-0a20-5c76-a553-7f6325afacfe"`
- `curated_feed_id` (`rssFeedCreate.curated_feed_id`; string, optional) — UUID of a curated feed to subscribe to. Provide exactly one of url or curated_feed_id. The account must have feed creation entitlement and not exceed feed allowance.
  - format: `uuid`
- `display_name` (`rssFeedCreate.display_name`; string, optional, nullable) — Override the feed's display name. Null clears it; omit to keep existing or derived value.
  - maxLength: `255`
- `enabled` (`rssFeedCreate.enabled`; boolean, optional) — Whether to actively poll the feed. Default true.
  - default: `true`
- `poll_interval_s` (`rssFeedCreate.poll_interval_s`; integer, optional) — Polling interval in seconds (60-86400). Default 300s (5 minutes).
  - maximum: `86400` · minimum: `60` · default: `300`
- `tagging_enabled` (`rssFeedCreate.tagging_enabled`; boolean, optional) — When enabled, new articles from this feed are tagged automatically by AI. Changes apply to articles processed afterwards. Default false.
  - default: `false`
- `title` (`rssFeedCreate.title`; string, optional, nullable) — Override the feed's title. Null clears it; omit to keep existing or derived value.
  - maxLength: `255`
- `url` (`rssFeedCreate.url`; string, optional) — HTTPS RSS feed URL. Provide exactly one of url or curated_feed_id. The account must have feed creation entitlement and not exceed feed allowance.
  - format: `uri` · maxLength: `2048`

## Example request

```json
{
  "category_id": "b12a0fd6-f7b9-5393-9ef3-f888d506c550",
  "curated_feed_id": "2c1607a2-d563-45b0-8e46-26fad92d01ab",
  "display_name": "string",
  "enabled": true,
  "poll_interval_s": 300,
  "tagging_enabled": false,
  "title": "string",
  "url": "http://example.com"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals feeds create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/feeds \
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

const feed = await client.cloudforceOne.threatSignals.feeds.create({ account_id: 'account_id' });

console.log(feed.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
feed = client.cloudforce_one.threat_signals.feeds.create(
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
  feed, err := client.CloudforceOne.ThreatSignals.Feeds.New(context.TODO(), cloudforce_one.ThreatSignalFeedNewParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", feed.ID)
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

- `errors` (`rssFeedCreate.response.201.errors`; array of object, required)
  - `message` (`rssFeedCreate.response.201.errors.message`; string, required)
- `messages` (`rssFeedCreate.response.201.messages`; array of object, required)
  - `message` (`rssFeedCreate.response.201.messages.message`; string, required)
  - `code` (`rssFeedCreate.response.201.messages.code`; number, optional)
  - `expected` (`rssFeedCreate.response.201.messages.expected`; string, optional)
  - `path` (`rssFeedCreate.response.201.messages.path`; array of string, optional)
- `result` (`rssFeedCreate.response.201.result`; object, required)
  - `articles` (`rssFeedCreate.response.201.result.articles`; object, required) — Beta. Article stats of the feed, counted when the feed is read.
    - `last_fetched_at` (`rssFeedCreate.response.201.result.articles.last_fetched_at`; string, required, nullable) — When the feed's newest stored article was fetched. Null when it has none.
      - format: `date-time`
    - `total` (`rssFeedCreate.response.201.result.articles.total`; integer, required) — Number of the feed's stored articles.
      - minimum: `0`
  - `category_id` (`rssFeedCreate.response.201.result.category_id`; string, required, nullable) — Feed category identifier. Null when unset.
  - `category_name` (`rssFeedCreate.response.201.result.category_name`; string, required, nullable) — Display name of the feed category. Null when unset or unresolvable.
  - `created_at` (`rssFeedCreate.response.201.result.created_at`; string, required)
  - `curated_feed_id` (`rssFeedCreate.response.201.result.curated_feed_id`; string, required, nullable) — Curated catalog feed this subscription was created from. Null for custom feeds.
  - `display_name` (`rssFeedCreate.response.201.result.display_name`; string, required, nullable)
  - `enabled` (`rssFeedCreate.response.201.result.enabled`; boolean, required)
  - `id` (`rssFeedCreate.response.201.result.id`; string, required)
    - format: `uuid`
  - `issues` (`rssFeedCreate.response.201.result.issues`; array of object, required) — Beta. Problems that affect the feed now. Empty when the last poll succeeded, the feed was not polled yet, or it is disabled.
    - `code` (`rssFeedCreate.response.201.result.issues.code`; string, required) — Issue code. Known values: `feed_forbidden`: the feed's site denied access to the feed. `feed_not_found`: the feed URL returns not found or gone. `feed_unreadable`: the response is not a readable RSS or Atom feed, or is too large. `feed_unreachable`: the feed could not be reached (network, timeout, rate limit, redirect or other HTTP error); polling retries automatically. `content_blocked`: the feed polls, but its site blocks Threat Signals from reading its article pages (the newest articles were refused or got a bot-protection challenge). More codes may be added: treat an unknown code as a generic issue.
      - example: `"feed_forbidden"`
    - `message` (`rssFeedCreate.response.201.result.issues.message`; string, required) — A general, human-readable description of the issue.
  - `last_polled_at` (`rssFeedCreate.response.201.result.last_polled_at`; string, required, nullable)
  - `poll` (`rssFeedCreate.response.201.result.poll`; object, required) — Beta. Polling health of the feed.
    - `consecutive_failures` (`rssFeedCreate.response.201.result.poll.consecutive_failures`; integer, required) — Failed polls since the last success. 0 after a successful poll.
      - minimum: `0`
    - `last_success_at` (`rssFeedCreate.response.201.result.poll.last_success_at`; string, required, nullable) — When a poll of the feed last succeeded. Null when none has.
      - format: `date-time`
  - `poll_interval_s` (`rssFeedCreate.response.201.result.poll_interval_s`; integer, required)
  - `source_type` (`rssFeedCreate.response.201.result.source_type`; string, required) — `custom` for a feed added by URL, `curated` for a curated catalog feed.
    - example: `"custom"`
  - `status` (`rssFeedCreate.response.201.result.status`; string, required) — Polling health: `active`, or `error` after a failed poll.
    - example: `"active"`
  - `subscribed_at` (`rssFeedCreate.response.201.result.subscribed_at`; string, required, nullable)
  - `tagging_enabled` (`rssFeedCreate.response.201.result.tagging_enabled`; boolean, required) — When enabled, new articles from this feed are tagged automatically by AI. Changes apply to articles processed afterwards.
  - `title` (`rssFeedCreate.response.201.result.title`; string, required, nullable)
  - `updated_at` (`rssFeedCreate.response.201.result.updated_at`; string, required)
  - `url` (`rssFeedCreate.response.201.result.url`; string, required)
- `success` (`rssFeedCreate.response.201.success`; boolean, required)
  - one of `true`

### 403

Access forbidden.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "custom_feed_count": 0,
      "custom_feed_limit": 0,
      "expected": "string",
      "message": "string",
      "path": [
        "string"
      ],
      "reason": "threat_signals_feed_limit"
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

- `errors` (`rssFeedCreate.response.403.errors`; array of object, required)
  - `message` (`rssFeedCreate.response.403.errors.message`; string, required)
  - `code` (`rssFeedCreate.response.403.errors.code`; number, optional)
  - `custom_feed_count` (`rssFeedCreate.response.403.errors.custom_feed_count`; integer, optional) — The current count of custom feeds for the account.
    - minimum: `0`
  - `custom_feed_limit` (`rssFeedCreate.response.403.errors.custom_feed_limit`; integer, optional) — The custom feed limit for the account.
    - minimum: `0`
  - `expected` (`rssFeedCreate.response.403.errors.expected`; string, optional)
  - `path` (`rssFeedCreate.response.403.errors.path`; array of string, optional)
  - `reason` (`rssFeedCreate.response.403.errors.reason`; string, optional)
    - one of `"threat_signals_feed_limit"`
- `messages` (`rssFeedCreate.response.403.messages`; array of object, required)
  - `message` (`rssFeedCreate.response.403.messages.message`; string, required)
  - `code` (`rssFeedCreate.response.403.messages.code`; number, optional)
  - `expected` (`rssFeedCreate.response.403.messages.expected`; string, optional)
  - `path` (`rssFeedCreate.response.403.messages.path`; array of string, optional)
- `result` (`rssFeedCreate.response.403.result`; object, required)
- `success` (`rssFeedCreate.response.403.success`; boolean, required)
  - one of `false`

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

- `errors` (`rssFeedCreate.response.503.errors`; array of object, required)
  - `message` (`rssFeedCreate.response.503.errors.message`; string, required)
  - `code` (`rssFeedCreate.response.503.errors.code`; number, optional)
  - `expected` (`rssFeedCreate.response.503.errors.expected`; string, optional)
  - `path` (`rssFeedCreate.response.503.errors.path`; array of string, optional)
- `messages` (`rssFeedCreate.response.503.messages`; array of object, required)
  - `message` (`rssFeedCreate.response.503.messages.message`; string, required)
  - `code` (`rssFeedCreate.response.503.messages.code`; number, optional)
  - `expected` (`rssFeedCreate.response.503.messages.expected`; string, optional)
  - `path` (`rssFeedCreate.response.503.messages.path`; array of string, optional)
- `result` (`rssFeedCreate.response.503.result`; object, required)
- `success` (`rssFeedCreate.response.503.success`; boolean, required)
  - one of `false`

### 4XX

Client error response.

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

- `errors` (`rssFeedCreate.response.4XX.errors`; array of object, required)
  - `message` (`rssFeedCreate.response.4XX.errors.message`; string, required)
  - `code` (`rssFeedCreate.response.4XX.errors.code`; number, optional)
  - `expected` (`rssFeedCreate.response.4XX.errors.expected`; string, optional)
  - `path` (`rssFeedCreate.response.4XX.errors.path`; array of string, optional)
- `messages` (`rssFeedCreate.response.4XX.messages`; array of object, required)
  - `message` (`rssFeedCreate.response.4XX.messages.message`; string, required)
  - `code` (`rssFeedCreate.response.4XX.messages.code`; number, optional)
  - `expected` (`rssFeedCreate.response.4XX.messages.expected`; string, optional)
  - `path` (`rssFeedCreate.response.4XX.messages.path`; array of string, optional)
- `result` (`rssFeedCreate.response.4XX.result`; object, required)
- `success` (`rssFeedCreate.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/feeds/methods/create/index.md
