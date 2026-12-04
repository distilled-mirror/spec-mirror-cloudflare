---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: List Threat Signals articles
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Cloudforce One](https://developers.cloudflare.com/api/resources/cloudforce_one)

[Threat Signals](https://developers.cloudflare.com/api/resources/cloudforce_one/subresources/threat_signals)

[Articles](https://developers.cloudflare.com/api/resources/cloudforce_one/subresources/threat_signals/subresources/articles)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# List Threat Signals articles

GET/accounts/{account\_id}/cloudforce-one/v2/threat-signals/articles

Lists articles from the account’s Threat Signals feeds.

##### Security

API Token

The preferred authorization scheme for interacting with the Cloudflare API. [Create a token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/).

**Example:**`Authorization: Bearer Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY`

##### Accepted Permissions (at least one required)

`Cloudforce One Write` `Cloudforce One Read`

##### P ath ParametersExpand Collapse

account\_id: string

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

##### Q uery ParametersExpand Collapse

article\_id: optional array of string

Repeatable article UUID filter. Returns the union of matching account-owned articles; use this to list every Threat Signals article referenced by an indicator’s sources.

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20article_id%20%3E%20(schema)>)

cursor: optional string

Opaque cursor from a previous response’s `next_cursor`. When provided, pagination, ordering, totals, and article filters come from the cursor. Sending `per_page`, `sort`, `include_total`, or any article filter alongside it returns a 400 `CursorFilterConflictError`.

minLength1

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20cursor%20%3E%20(schema)>)

feed\_category: optional string

Exact match, after trimming, on a feed’s `category_id` or the legacy free-form category of an older feed. Omit to include every category. To filter by several categories, use feed\_category\_id.

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20feed_category%20%3E%20(schema)>)

<details>

<summary>

feed\_category\_id: optional array of "b12a0fd6-f7b9-5393-9ef3-f888d506c550" or "d5b70eaa-626f-5761-b55b-6d9590df49fb" or "3b572d2b-890d-5286-9433-f18c85079030" or 5 more

Repeatable feed category UUID filter, using the ids from the feed categories list. An article matches when its feed has any selected category; feeds without a category never match.

</summary>

One of the following:

"b12a0fd6-f7b9-5393-9ef3-f888d506c550"

<a href="#">Link to this property</a>

"d5b70eaa-626f-5761-b55b-6d9590df49fb"

<a href="#">Link to this property</a>

"3b572d2b-890d-5286-9433-f18c85079030"

<a href="#">Link to this property</a>

"17f90d3b-37d3-5241-8ad4-7d6abbc2006c"

<a href="#">Link to this property</a>

"c68f28e9-7e8f-5d4b-853b-f3076893a9ee"

<a href="#">Link to this property</a>

"bb0e4a94-38ab-5c14-80a7-28cee9f4b139"

<a href="#">Link to this property</a>

"b1ef66d9-a73c-58dc-b269-22d34dfd11f4"

<a href="#">Link to this property</a>

"ab02a976-0a20-5c76-a553-7f6325afacfe"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20feed_category_id%20%3E%20(schema)>)

feed\_id: optional array of string

Repeatable feed UUID filter. An article matches any selected feed. Omit to include articles from every account feed.

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20feed_id%20%3E%20(schema)>)

fetched\_after: optional string

Include articles fetched at or after this ISO 8601 date-time with Z or a numeric UTC offset; normalized to UTC.

formatdate-time

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20fetched_after%20%3E%20(schema)>)

fetched\_before: optional string

Include articles fetched at or before this ISO 8601 date-time with Z or a numeric UTC offset; normalized to UTC.

formatdate-time

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20fetched_before%20%3E%20(schema)>)

include\_total: optional boolean

When true on the first page, count matching articles and return an exact total. Defaults to false; cursor pages do not recalculate totals.

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20include_total%20%3E%20(schema)>)

<details>

<summary>

min\_relevance: optional "low" or "medium" or "high"

Beta. Return only articles at or above this relevance band for pir\_id, or for any active PIR when pir\_id is omitted. Excludes articles that have not been scored.

</summary>

One of the following:

"low"

<a href="#">Link to this property</a>

"medium"

<a href="#">Link to this property</a>

"high"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20min_relevance%20%3E%20(schema)>)

per\_page: optional number

Number of articles per cursor page, from 1 to 100. Defaults to 20.

maximum100

minimum1

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20per_page%20%3E%20(schema)>)

pir\_id: optional string

Beta. Active Priority Intelligence Requirement to report, filter, and sort relevance by. Omit to use each article’s most relevant active PIR. Returns a 400 error unless the PIR is active.

formatuuid

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20pir_id%20%3E%20(schema)>)

published\_after: optional string

Include articles published at or after this ISO 8601 date-time with Z or a numeric UTC offset; normalized to UTC.

formatdate-time

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20published_after%20%3E%20(schema)>)

published\_before: optional string

Include articles published at or before this ISO 8601 date-time with Z or a numeric UTC offset; normalized to UTC.

formatdate-time

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20published_before%20%3E%20(schema)>)

read: optional boolean

Filter by read state. Accepts true, false, 1, or 0; omit to include read and unread articles.

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20read%20%3E%20(schema)>)

search: optional string

NFC-normalized, trimmed literal substring filter on article titles; ASCII case-insensitive, from 1 to 500 characters.

maxLength500

minLength1

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20search%20%3E%20(schema)>)

<details>

<summary>

severity: optional array of "informational" or "low" or "medium" or 2 more

Beta. Repeatable intrinsic severity band filter. An article matches any selected band, the band reported as its severity. Excludes articles without a severity. Like the severity field, severity is reported only while the account has an active Priority Intelligence Requirement; otherwise no articles match.

</summary>

One of the following:

"informational"

<a href="#">Link to this property</a>

"low"

<a href="#">Link to this property</a>

"medium"

<a href="#">Link to this property</a>

"high"

<a href="#">Link to this property</a>

"critical"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20severity%20%3E%20(schema)>)

sort: optional string

Sort by fetched\_at, published\_at, title, or relevance (beta). Prefix the field with - for descending order; defaults to -fetched\_at. -relevance lists the most relevant articles first, by pir\_id or by each article’s most relevant active PIR, with unscored articles last.

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20sort%20%3E%20(schema)>)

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

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20source_type%20%3E%20(schema)>)

Deprecatedtag: optional string

Legacy human-readable tag-value filter. Ignored when tag\_id is supplied; prefer tag\_id.

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20tag%20%3E%20(schema)>)

<details>

<summary>

tag\_applied\_by: optional "ai" or "analyst" or "system"

Assignment provenance filter. When combined with tag\_id or tag\_category\_id, the matching assignment must have this provenance.

</summary>

One of the following:

"ai"

<a href="#">Link to this property</a>

"analyst"

<a href="#">Link to this property</a>

"system"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20tag_applied_by%20%3E%20(schema)>)

Deprecatedtag\_category: optional string

Legacy category-name disambiguator for tag. It has no effect without tag; prefer tag\_category\_id.

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20tag_category%20%3E%20(schema)>)

tag\_category\_id: optional array of string

Repeatable tag-category UUID filter. An article matches any selected category; when tag\_id is also present, the tag and category groups are ANDed.

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20tag_category_id%20%3E%20(schema)>)

tag\_id: optional array of string

Repeatable tag UUID filter. An article matches any selected tag.

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20tag_id%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

errors: array of object { message }

</summary>

message: string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(network%20schema)%20%3E%20(property)%20errors>)

<details>

<summary>

result: object { articles, has\_more, next\_cursor, 2 more }

</summary>

<details>

<summary>

articles: array of object { id, dataset\_id, event\_id, 14 more }

</summary>

id: string

formatuuid

<a href="#">Link to this property</a>

dataset\_id: string

Threat Events dataset identifier for the article redirect. Null when the account feeds dataset mapping is unavailable.

<a href="#">Link to this property</a>

event\_id: string

Threat Events event identifier associated with this article for a UI redirect. Null when no event has been linked.

<a href="#">Link to this property</a>

feed\_display\_name: string

<a href="#">Link to this property</a>

feed\_id: string

formatuuid

<a href="#">Link to this property</a>

fetched\_at: string

<a href="#">Link to this property</a>

link: string

<a href="#">Link to this property</a>

<details>

<summary>

processing: object { content, done, enrichment, indicators }

Processing status of each stage. content runs first, then indicators and enrichment. Null when it could not be read.

</summary>

<details>

<summary>

content: "pending" or "running" or "succeeded" or 2 more

pending: not started. running: in progress. succeeded: finished, including when there was nothing to extract. failed: stopped without finishing; a later recovery can still finish it. skipped: not run, because it is disabled or an earlier stage failed or was skipped.

</summary>

One of the following:

"pending"

<a href="#">Link to this property</a>

"running"

<a href="#">Link to this property</a>

"succeeded"

<a href="#">Link to this property</a>

"failed"

<a href="#">Link to this property</a>

"skipped"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

done: boolean

True when every stage succeeded, failed or was skipped. Clients can stop polling then.

<a href="#">Link to this property</a>

<details>

<summary>

enrichment: "pending" or "running" or "succeeded" or 2 more

pending: not started. running: in progress. succeeded: finished, including when there was nothing to extract. failed: stopped without finishing; a later recovery can still finish it. skipped: not run, because it is disabled or an earlier stage failed or was skipped.

</summary>

One of the following:

"pending"

<a href="#">Link to this property</a>

"running"

<a href="#">Link to this property</a>

"succeeded"

<a href="#">Link to this property</a>

"failed"

<a href="#">Link to this property</a>

"skipped"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

indicators: "pending" or "running" or "succeeded" or 2 more

pending: not started. running: in progress. succeeded: finished, including when there was nothing to extract. failed: stopped without finishing; a later recovery can still finish it. skipped: not run, because it is disabled or an earlier stage failed or was skipped.

</summary>

One of the following:

"pending"

<a href="#">Link to this property</a>

"running"

<a href="#">Link to this property</a>

"succeeded"

<a href="#">Link to this property</a>

"failed"

<a href="#">Link to this property</a>

"skipped"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

published\_at: string

<a href="#">Link to this property</a>

read: boolean

<a href="#">Link to this property</a>

read\_at: string

<a href="#">Link to this property</a>

<details>

<summary>

relevance: object { band, pir\_id, pirs }

Beta. The article’s relevance to the account’s active Priority Intelligence Requirements. Null when the article has not been scored against them, including when the account has no active PIRs, or has not been scored against the requested pir\_id.

</summary>

<details>

<summary>

band: "low" or "medium" or "high"

Beta. How relevant the article is to a Priority Intelligence Requirement: high, medium, or low. Cloudflare may change the scores behind each band as relevance scoring is calibrated.

</summary>

One of the following:

"low"

<a href="#">Link to this property</a>

"medium"

<a href="#">Link to this property</a>

"high"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

pir\_id: string

Beta. The pir\_id requested from the article list, or otherwise the account’s most relevant active PIR for this article.

formatuuid

<a href="#">Link to this property</a>

<details>

<summary>

pirs: array of object { band, pir\_id, requirement\_basis }

Beta. Every active PIR the article was scored against, most relevant first. Draft and deleted PIRs are excluded.

</summary>

<details>

<summary>

band: "low" or "medium" or "high"

Beta. How relevant the article is to a Priority Intelligence Requirement: high, medium, or low. Cloudflare may change the scores behind each band as relevance scoring is calibrated.

</summary>

One of the following:

"low"

<a href="#">Link to this property</a>

"medium"

<a href="#">Link to this property</a>

"high"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

pir\_id: string

formatuuid

<a href="#">Link to this property</a>

<details>

<summary>

requirement\_basis: "current" or "saved"

Beta. current: scored against the PIR’s current requirement. saved: the PIR’s structured definition no longer generates a valid requirement, for example because its topic was retired, so the requirement from its last save was scored instead.

</summary>

One of the following:

"current"

<a href="#">Link to this property</a>

"saved"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

relevance\_coverage: "current" or "stale" or "pending" or "unavailable"

Beta. Whether relevance and severity reflect the account’s current Priority Intelligence Requirements, organization profile, and the article’s current content. current: they do. stale: they were scored before a change; articles fetched in the last 7 days are being rescored, older articles keep these scores. pending: not scored yet, fetched in the last 7 days. unavailable: not scored, and will not be scored automatically, because it was fetched more than 7 days ago or processing failed. Updates to managed topics can take up to a day to mark scores stale. Null when the account has no active PIRs or none of its articles has been scored yet.

</summary>

One of the following:

"current"

<a href="#">Link to this property</a>

"stale"

<a href="#">Link to this property</a>

"pending"

<a href="#">Link to this property</a>

"unavailable"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

severity: "informational" or "low" or "medium" or 2 more

Beta. Intrinsic article severity band, from informational to critical, independent of any organisation or Priority Intelligence Requirement. Null when the account has no active Priority Intelligence Requirements, scoring has not completed, or a historic article has not entered an automatic rescore window.

</summary>

One of the following:

"informational"

<a href="#">Link to this property</a>

"low"

<a href="#">Link to this property</a>

"medium"

<a href="#">Link to this property</a>

"high"

<a href="#">Link to this property</a>

"critical"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

summary: string

Persisted enrichment summary. Null until enrichment produces a summary.

<a href="#">Link to this property</a>

<details>

<summary>

tags: array of object { applied\_by, categoryId, uuid, value }

</summary>

<details>

<summary>

applied\_by: "ai" or "analyst" or "system"

</summary>

One of the following:

"ai"

<a href="#">Link to this property</a>

"analyst"

<a href="#">Link to this property</a>

"system"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

categoryId: string

formatuuid

<a href="#">Link to this property</a>

uuid: string

formatuuid

<a href="#">Link to this property</a>

value: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

title: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

has\_more: boolean

<a href="#">Link to this property</a>

next\_cursor: string

<a href="#">Link to this property</a>

total\_count: number

<a href="#">Link to this property</a>

total\_count\_is\_exact: boolean

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: true

[Link to this property](#)%20cloudforce_one.threat_signals.articles%20%3E%20(method)%20list%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### List Threat Signals articles

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles \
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
  "result": {
    "articles": [
      {
        "id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
        "dataset_id": "dataset_id",
        "event_id": "event_id",
        "feed_display_name": "feed_display_name",
        "feed_id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
        "fetched_at": "fetched_at",
        "link": "link",
        "processing": {
          "content": "pending",
          "done": true,
          "enrichment": "pending",
          "indicators": "pending"
        },
        "published_at": "published_at",
        "read": true,
        "read_at": "read_at",
        "relevance": {
          "band": "low",
          "pir_id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
          "pirs": [
            {
              "band": "low",
              "pir_id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
              "requirement_basis": "current"
            }
          ]
        },
        "relevance_coverage": "current",
        "severity": "informational",
        "summary": "summary",
        "tags": [
          {
            "applied_by": "ai",
            "categoryId": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
            "uuid": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
            "value": "value"
          }
        ],
        "title": "title"
      }
    ],
    "has_more": true,
    "next_cursor": "next_cursor",
    "total_count": 0,
    "total_count_is_exact": true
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
  "result": {
    "articles": [
      {
        "id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
        "dataset_id": "dataset_id",
        "event_id": "event_id",
        "feed_display_name": "feed_display_name",
        "feed_id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
        "fetched_at": "fetched_at",
        "link": "link",
        "processing": {
          "content": "pending",
          "done": true,
          "enrichment": "pending",
          "indicators": "pending"
        },
        "published_at": "published_at",
        "read": true,
        "read_at": "read_at",
        "relevance": {
          "band": "low",
          "pir_id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
          "pirs": [
            {
              "band": "low",
              "pir_id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
              "requirement_basis": "current"
            }
          ]
        },
        "relevance_coverage": "current",
        "severity": "informational",
        "summary": "summary",
        "tags": [
          {
            "applied_by": "ai",
            "categoryId": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
            "uuid": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
            "value": "value"
          }
        ],
        "title": "title"
      }
    ],
    "has_more": true,
    "next_cursor": "next_cursor",
    "total_count": 0,
    "total_count_is_exact": true
  },
  "success": true
}
```