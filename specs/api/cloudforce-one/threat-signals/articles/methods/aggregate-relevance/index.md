---
title: "Count Threat Signals articles by relevance band"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Count Threat Signals articles by relevance band

Path: API Reference › Cloudforce One › Threat Signals › Articles

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/relevance/aggregate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/relevance/aggregate`

Beta. Counts the account's Threat Signals articles in each relevance band, for each active Priority Intelligence Requirement and across all of them. Uses the same PIRs as article relevance: active PIRs, including those the matcher paused; drafts and deleted PIRs are excluded. Articles not scored against a PIR are not counted for it. The combined counts place each article once, in the band of its best score, so they are not the sum of the per-PIR counts. read counts only read or only unread articles. All counts are read together and are exact.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleRelevanceAggregate.path.account_id`; string, required)

## Query parameters

- `published_after` (`rssArticleRelevanceAggregate.query.published_after`; string, optional) — Include articles published at or after this ISO 8601 date-time with Z or a numeric UTC offset; normalized to UTC.
  - format: `date-time`
- `published_before` (`rssArticleRelevanceAggregate.query.published_before`; string, optional) — Include articles published at or before this ISO 8601 date-time with Z or a numeric UTC offset; normalized to UTC.
  - format: `date-time`
- `read` (`rssArticleRelevanceAggregate.query.read`; boolean, optional) — Filter by read state. Accepts true, false, 1, or 0; omit to include read and unread articles.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles aggregate-relevance
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles/relevance/aggregate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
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
  "result": {
    "combined": {
      "articles": {
        "high": 0,
        "low": 0,
        "medium": 0
      },
      "stale_articles": 0
    },
    "priorities": [
      {
        "articles": {
          "high": 0,
          "low": 0,
          "medium": 0
        },
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08"
      }
    ]
  },
  "success": true
}
```

- `errors` (`rssArticleRelevanceAggregate.response.200.errors`; array of object, required)
  - `message` (`rssArticleRelevanceAggregate.response.200.errors.message`; string, required)
- `result` (`rssArticleRelevanceAggregate.response.200.result`; object, required)
  - `combined` (`rssArticleRelevanceAggregate.response.200.result.combined`; object, required)
    - `articles` (`rssArticleRelevanceAggregate.response.200.result.combined.articles`; object, required) — Beta. Number of articles in each band, each counted once, in the band of its best score across the active PIRs. Not the sum of the per-PIR counts: an article can be relevant to several PIRs. Articles not scored against any active PIR are not counted.
      - `high` (`rssArticleRelevanceAggregate.response.200.result.combined.articles.high`; integer, required)
        - minimum: `0`
      - `low` (`rssArticleRelevanceAggregate.response.200.result.combined.articles.low`; integer, required)
        - minimum: `0`
      - `medium` (`rssArticleRelevanceAggregate.response.200.result.combined.articles.medium`; integer, required)
        - minimum: `0`
    - `stale_articles` (`rssArticleRelevanceAggregate.response.200.result.combined.stale_articles`; integer, required) — Beta. How many of the articles counted in articles have stale scores, from before a change to the account's Priority Intelligence Requirements, organization profile, or the article's content. They are counted by those scores; see the article list's relevance_coverage.
      - minimum: `0`
  - `priorities` (`rssArticleRelevanceAggregate.response.200.result.priorities`; array of object, required) — Beta. Each active PIR, including PIRs the matcher paused, ordered by ID. Drafts and deleted PIRs are excluded.
    - `articles` (`rssArticleRelevanceAggregate.response.200.result.priorities.articles`; object, required) — Beta. Number of articles in each band of their score against this PIR. Articles not scored against it are not counted.
      - `high` (`rssArticleRelevanceAggregate.response.200.result.priorities.articles.high`; integer, required)
        - minimum: `0`
      - `low` (`rssArticleRelevanceAggregate.response.200.result.priorities.articles.low`; integer, required)
        - minimum: `0`
      - `medium` (`rssArticleRelevanceAggregate.response.200.result.priorities.articles.medium`; integer, required)
        - minimum: `0`
    - `id` (`rssArticleRelevanceAggregate.response.200.result.priorities.id`; string, required) — Active Priority Intelligence Requirement ID.
      - format: `uuid`
- `success` (`rssArticleRelevanceAggregate.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/methods/aggregate-relevance/index.md
