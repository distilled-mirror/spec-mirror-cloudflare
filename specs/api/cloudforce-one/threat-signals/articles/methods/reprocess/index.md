---
title: "Reprocess a Threat Signals article"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Reprocess a Threat Signals article

Path: API Reference › Cloudforce One › Threat Signals › Articles

`POST /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/reprocess`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/reprocess`

Synchronously re-runs every processing step for a Threat Signals article: pull content, clean content, extract IOCs, filter IOCs, summary, CVE tags, IOC context, article tags, and Event publication. Replaces the article's summary, AI tags, and indicators; indicators no longer found are removed. Creates a Threat Event only when the article has none; an existing Event is never updated. Takes over the article from any queued processing. Requires a paid Threat Signals subscription and the Cloudforce One Write permission.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleReprocess.path.account_id`; string, required)
- `article_id` (`rssArticleReprocess.path.article_id`; string, required) — Threat Signals article UUID
  - format: `uuid`

## Example request

```json
{}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles reprocess <article-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles/$ARTICLE_ID/reprocess \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Threat Signals response.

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
  "result": {
    "article_id": "e4aad634-3311-4e79-b165-3911549b3b29",
    "event_id": "string",
    "outcome": "completed",
    "pending_retry": true,
    "steps": [
      {
        "outcome": "completed",
        "step": "pull"
      }
    ]
  },
  "success": true
}
```

- `errors` (`rssArticleReprocess.response.200.errors`; array of object, required)
  - `message` (`rssArticleReprocess.response.200.errors.message`; string, required)
  - `code` (`rssArticleReprocess.response.200.errors.code`; number, optional)
  - `expected` (`rssArticleReprocess.response.200.errors.expected`; string, optional)
  - `path` (`rssArticleReprocess.response.200.errors.path`; array of string, optional)
- `messages` (`rssArticleReprocess.response.200.messages`; array of object, required)
  - `message` (`rssArticleReprocess.response.200.messages.message`; string, required)
  - `code` (`rssArticleReprocess.response.200.messages.code`; number, optional)
  - `expected` (`rssArticleReprocess.response.200.messages.expected`; string, optional)
  - `path` (`rssArticleReprocess.response.200.messages.path`; array of string, optional)
- `result` (`rssArticleReprocess.response.200.result`; object, required)
  - `article_id` (`rssArticleReprocess.response.200.result.article_id`; string, required)
    - format: `uuid`
  - `event_id` (`rssArticleReprocess.response.200.result.event_id`; string, required, nullable) — The article's Threat Event ID after the run, or null when it has none or its existence could not be confirmed. An existing Event is never updated by reprocessing.
  - `outcome` (`rssArticleReprocess.response.200.result.outcome`; string, required) — `completed` when every step succeeded, `failed` when at least one step failed, or `superseded` when another reprocess took over the article during this run.
    - one of `"completed"`, `"failed"`, `"superseded"`
  - `pending_retry` (`rssArticleReprocess.response.200.result.pending_retry`; boolean, required) — True when the article returned to pending and the next feed poll will retry it.
  - `steps` (`rssArticleReprocess.response.200.result.steps`; array of object, required) — Per-step result, in pipeline order.
    - `outcome` (`rssArticleReprocess.response.200.result.steps.outcome`; string, required)
      - one of `"completed"`, `"noop"`, `"failed"`, `"skipped"`
    - `step` (`rssArticleReprocess.response.200.result.steps.step`; string, required)
      - one of `"pull"`, `"clean"`, `"extract"`, `"filter"`, `"summary"`, `"cves"`, `"ioc_context"`, `"tags"`, `"event"`
- `success` (`rssArticleReprocess.response.200.success`; boolean, required)
  - one of `true`

### 403

Access forbidden.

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
      ],
      "reason": "free_skill_run_disabled"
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

- `errors` (`rssArticleReprocess.response.403.errors`; array of object, required)
  - `message` (`rssArticleReprocess.response.403.errors.message`; string, required)
  - `code` (`rssArticleReprocess.response.403.errors.code`; number, optional)
  - `expected` (`rssArticleReprocess.response.403.errors.expected`; string, optional)
  - `path` (`rssArticleReprocess.response.403.errors.path`; array of string, optional)
  - `reason` (`rssArticleReprocess.response.403.errors.reason`; string, optional)
    - one of `"free_skill_run_disabled"`
- `messages` (`rssArticleReprocess.response.403.messages`; array of object, required)
  - `message` (`rssArticleReprocess.response.403.messages.message`; string, required)
  - `code` (`rssArticleReprocess.response.403.messages.code`; number, optional)
  - `expected` (`rssArticleReprocess.response.403.messages.expected`; string, optional)
  - `path` (`rssArticleReprocess.response.403.messages.path`; array of string, optional)
- `result` (`rssArticleReprocess.response.403.result`; object, required)
- `success` (`rssArticleReprocess.response.403.success`; boolean, required)
  - one of `false`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/methods/reprocess/index.md
