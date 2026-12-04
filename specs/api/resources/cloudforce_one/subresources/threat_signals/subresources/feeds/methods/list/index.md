---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: List Threat Signals feeds
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Cloudforce One](https://developers.cloudflare.com/api/resources/cloudforce_one)

[Threat Signals](https://developers.cloudflare.com/api/resources/cloudforce_one/subresources/threat_signals)

[Feeds](https://developers.cloudflare.com/api/resources/cloudforce_one/subresources/threat_signals/subresources/feeds)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# List Threat Signals feeds

GET/accounts/{account\_id}/cloudforce-one/v2/threat-signals/feeds

Lists the account’s Threat Signals feed subscriptions.

##### Security

API Token

The preferred authorization scheme for interacting with the Cloudflare API. [Create a token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/).

**Example:**`Authorization: Bearer Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY`

##### Accepted Permissions (at least one required)

`Cloudforce One Write` `Cloudforce One Read`

##### P ath ParametersExpand Collapse

account\_id: string

[Link to this property](#)%20cloudforce_one.threat_signals.feeds%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

##### Q uery ParametersExpand Collapse

category: optional string

Exact feed-category filter, up to 100 characters: a feed’s `category_id` from the feed categories list, or the legacy free-form category of an older feed. Omit to include all categories.

maxLength100

[Link to this property](#)%20cloudforce_one.threat_signals.feeds%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20category%20%3E%20(schema)>)

enabled: optional boolean

Filter by enabled state. Accepts true, false, 1, or 0; omit to include enabled and disabled feeds.

[Link to this property](#)%20cloudforce_one.threat_signals.feeds%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20enabled%20%3E%20(schema)>)

limit: optional number

Optional 1–100 alias for per\_page. When provided, limit takes precedence.

maximum100

minimum1

[Link to this property](#)%20cloudforce_one.threat_signals.feeds%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20limit%20%3E%20(schema)>)

page: optional number

1-based page number. Minimum 1; defaults to 1.

minimum1

[Link to this property](#)%20cloudforce_one.threat_signals.feeds%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20page%20%3E%20(schema)>)

per\_page: optional number

Number of feeds per page, from 1 to 100. Defaults to 20.

maximum100

minimum1

[Link to this property](#)%20cloudforce_one.threat_signals.feeds%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20per_page%20%3E%20(schema)>)

sort: optional string

Sort by created\_at, title, category (the category’s display name), or url. Prefix the field with - for descending order; defaults to -created\_at.

[Link to this property](#)%20cloudforce_one.threat_signals.feeds%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20sort%20%3E%20(schema)>)

<details>

<summary>

source\_type: optional "curated" or "custom"

Filter by curated or custom feed source. Omit to include both source types.

</summary>

One of the following:

"curated"

<a href="#">Link to this property</a>

"custom"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20cloudforce_one.threat_signals.feeds%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20source_type%20%3E%20(schema)>)

status: optional string

Exact stored polling-status filter, such as active or error. Omit to include every status.

[Link to this property](#)%20cloudforce_one.threat_signals.feeds%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20status%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

errors: array of object { message }

</summary>

message: string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20cloudforce_one.threat_signals.feeds%20%3E%20(method)%20list%20%3E%20(network%20schema)%20%3E%20(property)%20errors>)

<details>

<summary>

messages: array of object { message, code, expected, path }

</summary>

message: string

<a href="#">Link to this property</a>

code: optional number

<a href="#">Link to this property</a>

expected: optional string

<a href="#">Link to this property</a>

path: optional array of string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20cloudforce_one.threat_signals.feeds%20%3E%20(method)%20list%20%3E%20(network%20schema)%20%3E%20(property)%20messages>)

<details>

<summary>

result: object { count, custom\_feed\_count, custom\_feed\_limit, 4 more }

</summary>

count: number

Number of feeds on this page.

<a href="#">Link to this property</a>

custom\_feed\_count: number

The current count of custom feeds for the account.

minimum0

<a href="#">Link to this property</a>

custom\_feed\_limit: number

The resolved custom feed limit for the account.

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

feeds: array of object { id, articles, category\_id, 16 more }

</summary>

id: string

formatuuid

<a href="#">Link to this property</a>

<details>

<summary>

articles: object { last\_fetched\_at, total }

Beta. Article stats of the feed, counted when the feed is read.

</summary>

last\_fetched\_at: string

When the feed’s newest stored article was fetched. Null when it has none.

formatdate-time

<a href="#">Link to this property</a>

total: number

Number of the feed’s stored articles.

minimum0

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

category\_id: string

Feed category identifier. Null when unset.

<a href="#">Link to this property</a>

category\_name: string

Display name of the feed category. Null when unset or unresolvable.

<a href="#">Link to this property</a>

created\_at: string

<a href="#">Link to this property</a>

curated\_feed\_id: string

Curated catalog feed this subscription was created from. Null for custom feeds.

<a href="#">Link to this property</a>

display\_name: string

<a href="#">Link to this property</a>

enabled: boolean

<a href="#">Link to this property</a>

<details>

<summary>

issues: array of object { code, message }

Beta. Problems that affect the feed now. Empty when the last poll succeeded, the feed was not polled yet, or it is disabled.

</summary>

code: string

Issue code. Known values: <code>feed_forbidden</code>: the feed’s site denied access to the feed. <code>feed_not_found</code>: the feed URL returns not found or gone. <code>feed_unreadable</code>: the response is not a readable RSS or Atom feed, or is too large. <code>feed_unreachable</code>: the feed could not be reached (network, timeout, rate limit, redirect or other HTTP error); polling retries automatically. <code>content_blocked</code>: the feed polls, but its site blocks Threat Signals from reading its article pages (the newest articles were refused or got a bot-protection challenge). More codes may be added: treat an unknown code as a generic issue.

<a href="#">Link to this property</a>

message: string

A general, human-readable description of the issue.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

last\_polled\_at: string

<a href="#">Link to this property</a>

<details>

<summary>

poll: object { consecutive\_failures, last\_success\_at }

Beta. Polling health of the feed.

</summary>

consecutive\_failures: number

Failed polls since the last success. 0 after a successful poll.

minimum0

<a href="#">Link to this property</a>

last\_success\_at: string

When a poll of the feed last succeeded. Null when none has.

formatdate-time

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

poll\_interval\_s: number

<a href="#">Link to this property</a>

source\_type: string

<code>custom</code> for a feed added by URL, <code>curated</code> for a curated catalog feed.

<a href="#">Link to this property</a>

status: string

Polling health: <code>active</code>, or <code>error</code> after a failed poll.

<a href="#">Link to this property</a>

subscribed\_at: string

<a href="#">Link to this property</a>

tagging\_enabled: boolean

When enabled, new articles from this feed are tagged automatically by AI. Changes apply to articles processed afterwards.

<a href="#">Link to this property</a>

title: string

<a href="#">Link to this property</a>

updated\_at: string

<a href="#">Link to this property</a>

url: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

page: number

<a href="#">Link to this property</a>

per\_page: number

<a href="#">Link to this property</a>

total\_count: number

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20cloudforce_one.threat_signals.feeds%20%3E%20(method)%20list%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: true

[Link to this property](#)%20cloudforce_one.threat_signals.feeds%20%3E%20(method)%20list%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### List Threat Signals feeds

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/feeds \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

200 example

```
{
  "errors": [
    {
      "message": "message"
    }
  ],
  "messages": [
    {
      "message": "message",
      "code": 0,
      "expected": "expected",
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
        "id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
        "articles": {
          "last_fetched_at": "2019-12-27T18:11:19.117Z",
          "total": 0
        },
        "category_id": "category_id",
        "category_name": "category_name",
        "created_at": "created_at",
        "curated_feed_id": "curated_feed_id",
        "display_name": "display_name",
        "enabled": true,
        "issues": [
          {
            "code": "feed_forbidden",
            "message": "message"
          }
        ],
        "last_polled_at": "last_polled_at",
        "poll": {
          "consecutive_failures": 0,
          "last_success_at": "2019-12-27T18:11:19.117Z"
        },
        "poll_interval_s": 0,
        "source_type": "custom",
        "status": "active",
        "subscribed_at": "subscribed_at",
        "tagging_enabled": true,
        "title": "title",
        "updated_at": "updated_at",
        "url": "url"
      }
    ],
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

##### Returns Examples

200 example

```
{
  "errors": [
    {
      "message": "message"
    }
  ],
  "messages": [
    {
      "message": "message",
      "code": 0,
      "expected": "expected",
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
        "id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
        "articles": {
          "last_fetched_at": "2019-12-27T18:11:19.117Z",
          "total": 0
        },
        "category_id": "category_id",
        "category_name": "category_name",
        "created_at": "created_at",
        "curated_feed_id": "curated_feed_id",
        "display_name": "display_name",
        "enabled": true,
        "issues": [
          {
            "code": "feed_forbidden",
            "message": "message"
          }
        ],
        "last_polled_at": "last_polled_at",
        "poll": {
          "consecutive_failures": 0,
          "last_success_at": "2019-12-27T18:11:19.117Z"
        },
        "poll_interval_s": 0,
        "source_type": "custom",
        "status": "active",
        "subscribed_at": "subscribed_at",
        "tagging_enabled": true,
        "title": "title",
        "updated_at": "updated_at",
        "url": "url"
      }
    ],
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```