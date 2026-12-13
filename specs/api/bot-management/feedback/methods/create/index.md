---
title: "Submit a feedback report"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Submit a feedback report

Path: API Reference › Bot Management › Feedback

`POST /zones/{zone_id}/bot_management/feedback`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/bot_management/feedback`

Submit a feedback report for the specified zone. Use `type` to indicate whether the report is a false positive (good traffic flagged as bot) or a false negative (bot traffic missed). Furthermore, you can also use `expression` as a wirefilter to identify the affected traffic sample.

See more accepted API fields and expression types at https://developers.cloudflare.com/bots/concepts/feedback-loop/#api-fields and https://developers.cloudflare.com/bots/concepts/feedback-loop/#expression-fields, respectively.

Accepted token permissions (at least one required): `Bot Management Feedback Report Write`, `Bot Management Feedback Report Read`, `Bot Management Write`, `Bot Management Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`bot-management-zone-feedback-create.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `description` (`bot-management-zone-feedback-create.description`; string, required)
- `expression` (`bot-management-zone-feedback-create.expression`; string, required) — Wirefilter expression describing the traffic being reported.
- `first_request_seen_at` (`bot-management-zone-feedback-create.first_request_seen_at`; string, required)
  - format: `date-time`
- `last_request_seen_at` (`bot-management-zone-feedback-create.last_request_seen_at`; string, required)
  - format: `date-time`
- `requests` (`bot-management-zone-feedback-create.requests`; integer, required)
  - format: `int64`
- `requests_by_attribute` (`bot-management-zone-feedback-create.requests_by_attribute`; map of array\<object\>, required) — Top attributes contributing to the feedback sample. Keys include topASNs, topCountries, topHosts, topIPs, topJA3Hashes, topJA4s, topPaths, topUserAgents.
- `requests_by_score` (`bot-management-zone-feedback-create.requests_by_score`; map of integer, required) — Map of bot scores (1-99) to request counts. Sum must equal `requests`.
- `requests_by_score_src` (`bot-management-zone-feedback-create.requests_by_score_src`; map of integer, required) — Map of score source to request counts. Sum must equal `requests`.
- `type` (`bot-management-zone-feedback-create.type`; string, required) — Type of feedback report.
  - one of `"false_positive"`, `"false_negative"` · example: `"false_positive"`
- `subtype` (`bot-management-zone-feedback-create.subtype`; string, optional)

## Example requests

### False negative example

```json
{
  "description": "Automated scraping missed by detections",
  "expression": "http.host eq 'www.example.com' and http.request.uri.path starts_with '/products' and cf.bot_management.score gt 25",
  "first_request_seen_at": "2025-09-29T00:00:00Z",
  "last_request_seen_at": "2025-09-29T06:00:00Z",
  "requests": 2000,
  "requests_by_attribute": {
    "topIPs": [
      {
        "metric": "203.0.113.55",
        "requests": 400
      }
    ],
    "topJA3Hashes": [
      {
        "metric": "ab12cd34ef56...",
        "requests": 900
      }
    ]
  },
  "requests_by_score": {
    "30": 800,
    "40": 700,
    "50": 500
  },
  "requests_by_score_src": {
    "heuristics": 200,
    "ml": 1800
  },
  "subtype": "Scraping",
  "type": "false_negative"
}
```

### False positive example

```json
{
  "description": "Legitimate users flagged as bots during login",
  "expression": "http.host eq 'app.example.com' and http.request.uri.path starts_with '/login' and cf.bot_management.score lt 5",
  "first_request_seen_at": "2025-09-30T10:00:00Z",
  "last_request_seen_at": "2025-09-30T11:00:00Z",
  "requests": 500,
  "requests_by_attribute": {
    "topIPs": [
      {
        "metric": "198.51.100.23",
        "requests": 60
      }
    ],
    "topUserAgents": [
      {
        "metric": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/129.0.0.0 Safari/537.36",
        "requests": 220
      }
    ]
  },
  "requests_by_score": {
    "1": 120,
    "2": 150,
    "3": 130,
    "4": 100
  },
  "requests_by_score_src": {
    "heuristics": 50,
    "ml": 450
  },
  "subtype": "Login Abuse",
  "type": "false_positive"
}
```

## Code samples

### cf CLI

```cf
cf bot-management feedback create \
    --description <description> \
    --expression <expression> \
    --first-request-seen-at <first-request-seen-at> \
    --last-request-seen-at <last-request-seen-at> \
    --requests <requests> \
    --requests-by-attribute <requests-by-attribute> \
    --requests-by-score <requests-by-score> \
    --requests-by-score-src <requests-by-score-src> \
    --type <type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/bot_management/feedback \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"description":"Automated scraping missed by detections","expression":"http.host eq '"'"'www.example.com'"'"' and http.request.uri.path starts_with '"'"'/products'"'"' and cf.bot_management.score gt 25","first_request_seen_at":"2025-09-29T00:00:00Z","last_request_seen_at":"2025-09-29T06:00:00Z","requests":2000,"requests_by_attribute":{"topIPs":[{"metric":"203.0.113.55","requests":400}],"topJA3Hashes":[{"metric":"ab12cd34ef56...","requests":900}]},"requests_by_score":{"30":800,"40":700,"50":500},"requests_by_score_src":{"heuristics":200,"ml":1800},"subtype":"Scraping","type":"false_negative"}'
```

## Responses

### 201

Feedback report created

### 4XX

Feedback creation failure

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`bot-management-zone-feedback-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`bot-management-zone-feedback-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`bot-management-zone-feedback-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`bot-management-zone-feedback-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/bot-management/feedback/methods/create/index.md
