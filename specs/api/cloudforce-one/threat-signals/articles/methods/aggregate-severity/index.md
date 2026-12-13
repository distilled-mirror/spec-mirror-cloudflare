---
title: "Count Threat Signals articles by severity band"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Count Threat Signals articles by severity band

Path: API Reference › Cloudforce One › Threat Signals › Articles

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/severity/aggregate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/severity/aggregate`

Beta. Counts the account's Threat Signals articles in each intrinsic severity band. An article's band is the one reported as its severity, from informational to critical. Articles without a severity are not counted. Also counts, for each active Priority Intelligence Requirement, the articles scored against it. min_relevance counts only articles at or above a relevance band: overall, for any active PIR; per PIR, for that PIR, the same rule as the per-PIR relevance counts. pir_id counts for one active PIR only. read counts only read or only unread articles, in both articles and priorities. Like the article severity field, severity is reported only while the account has an active Priority Intelligence Requirement, including one the matcher paused; otherwise every count is zero and priorities is empty. All counts are read together and are exact.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleSeverityAggregate.path.account_id`; string, required)

## Query parameters

- `published_after` (`rssArticleSeverityAggregate.query.published_after`; string, optional) — Include articles published at or after this ISO 8601 date-time with Z or a numeric UTC offset; normalized to UTC.
  - format: `date-time`
- `published_before` (`rssArticleSeverityAggregate.query.published_before`; string, optional) — Include articles published at or before this ISO 8601 date-time with Z or a numeric UTC offset; normalized to UTC.
  - format: `date-time`
- `read` (`rssArticleSeverityAggregate.query.read`; boolean, optional) — Filter by read state. Accepts true, false, 1, or 0; omit to include read and unread articles.
- `pir_id` (`rssArticleSeverityAggregate.query.pir_id`; string, optional) — Beta. Active Priority Intelligence Requirement to count for. articles then counts only articles scored against it, min_relevance applies to its score, and priorities lists only it. Returns a 400 error unless the PIR is active.
  - format: `uuid`
- `min_relevance` (`rssArticleSeverityAggregate.query.min_relevance`; string, optional) — Beta. Count only articles at or above this relevance band: in articles, for any active Priority Intelligence Requirement, as the article list's min_relevance does without pir_id; in each priority, for that PIR. Excludes articles that have not been scored against an active PIR.
  - one of `"low"`, `"medium"`, `"high"`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles aggregate-severity
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles/severity/aggregate \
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
    "articles": {
      "critical": 0,
      "high": 0,
      "informational": 0,
      "low": 0,
      "medium": 0
    },
    "priorities": [
      {
        "articles": {
          "critical": 0,
          "high": 0,
          "informational": 0,
          "low": 0,
          "medium": 0
        },
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08"
      }
    ],
    "stale_articles": 0
  },
  "success": true
}
```

- `errors` (`rssArticleSeverityAggregate.response.200.errors`; array of object, required)
  - `message` (`rssArticleSeverityAggregate.response.200.errors.message`; string, required)
- `result` (`rssArticleSeverityAggregate.response.200.result`; object, required)
  - `articles` (`rssArticleSeverityAggregate.response.200.result.articles`; object, required) — Beta. Number of articles in each severity band, the band reported as the article's severity. Articles without a severity are not counted, and every count is zero when the account has no active Priority Intelligence Requirements.
    - `critical` (`rssArticleSeverityAggregate.response.200.result.articles.critical`; integer, required)
      - minimum: `0`
    - `high` (`rssArticleSeverityAggregate.response.200.result.articles.high`; integer, required)
      - minimum: `0`
    - `informational` (`rssArticleSeverityAggregate.response.200.result.articles.informational`; integer, required)
      - minimum: `0`
    - `low` (`rssArticleSeverityAggregate.response.200.result.articles.low`; integer, required)
      - minimum: `0`
    - `medium` (`rssArticleSeverityAggregate.response.200.result.articles.medium`; integer, required)
      - minimum: `0`
  - `priorities` (`rssArticleSeverityAggregate.response.200.result.priorities`; array of object, required) — Beta. Each active PIR, including PIRs the matcher paused, ordered by ID. Drafts and deleted PIRs are excluded. An article can count toward several PIRs, so these are not parts of articles.
    - `articles` (`rssArticleSeverityAggregate.response.200.result.priorities.articles`; object, required) — Beta. Number of articles scored against this PIR in each severity band. With min_relevance, only articles whose relevance to this PIR is at or above that band. Articles without a severity are not counted.
      - `critical` (`rssArticleSeverityAggregate.response.200.result.priorities.articles.critical`; integer, required)
        - minimum: `0`
      - `high` (`rssArticleSeverityAggregate.response.200.result.priorities.articles.high`; integer, required)
        - minimum: `0`
      - `informational` (`rssArticleSeverityAggregate.response.200.result.priorities.articles.informational`; integer, required)
        - minimum: `0`
      - `low` (`rssArticleSeverityAggregate.response.200.result.priorities.articles.low`; integer, required)
        - minimum: `0`
      - `medium` (`rssArticleSeverityAggregate.response.200.result.priorities.articles.medium`; integer, required)
        - minimum: `0`
    - `id` (`rssArticleSeverityAggregate.response.200.result.priorities.id`; string, required) — Active Priority Intelligence Requirement ID.
      - format: `uuid`
  - `stale_articles` (`rssArticleSeverityAggregate.response.200.result.stale_articles`; integer, required) — Beta. How many of the articles counted in articles have stale scores, from before a change to the account's Priority Intelligence Requirements, organization profile, or the article's content. They are counted by those scores; see the article list's relevance_coverage.
    - minimum: `0`
- `success` (`rssArticleSeverityAggregate.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/methods/aggregate-severity/index.md
