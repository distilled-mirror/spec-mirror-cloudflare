---
title: "List zone feedback reports"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List zone feedback reports

Path: API Reference › Bot Management › Feedback

`GET /zones/{zone_id}/bot_management/feedback`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/bot_management/feedback`

Returns all feedback reports previously submitted for the specified zone. Feedback reports help improve detection by sharing samples of traffic that were misclassified as bots or humans.

Accepted token permissions (at least one required): `Bot Management Feedback Report Write`, `Bot Management Feedback Report Read`, `Bot Management Write`, `Bot Management Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`bot-management-zone-feedback-list.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf bot-management feedback list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/bot_management/feedback \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of feedback reports

#### Example

```json
[
  {
    "created_at": "2025-10-01T12:00:00Z",
    "description": "Legitimate checkout traffic was blocked as bots",
    "expression": "(http.host eq 'shop.example.com' and http.request.uri.path starts_with '/checkout') and cf.bot_management.score lt 5",
    "first_request_seen_at": "2025-09-30T08:00:00Z",
    "last_request_seen_at": "2025-09-30T09:00:00Z",
    "requests": 1200,
    "requests_by_attribute": {
      "topIPs": [
        {
          "metric": "203.0.113.10",
          "requests": 180
        },
        {
          "metric": "203.0.113.11",
          "requests": 150
        }
      ],
      "topPaths": [
        {
          "metric": "/checkout",
          "requests": 1000
        }
      ]
    },
    "requests_by_score": {
      "1": 200,
      "2": 300,
      "3": 400,
      "4": 300
    },
    "requests_by_score_src": {
      "heuristics": 200,
      "machine_learning": 1000
    },
    "subtype": "Spamming",
    "type": "false_positive"
  }
]
```

- `description` (`bot-management-zone-feedback-list.response.200.description`; string, required)
- `expression` (`bot-management-zone-feedback-list.response.200.expression`; string, required) — Wirefilter expression describing the traffic being reported.
- `first_request_seen_at` (`bot-management-zone-feedback-list.response.200.first_request_seen_at`; string, required)
  - format: `date-time`
- `last_request_seen_at` (`bot-management-zone-feedback-list.response.200.last_request_seen_at`; string, required)
  - format: `date-time`
- `requests` (`bot-management-zone-feedback-list.response.200.requests`; integer, required)
  - format: `int64`
- `requests_by_attribute` (`bot-management-zone-feedback-list.response.200.requests_by_attribute`; map of array\<object\>, required) — Top attributes contributing to the feedback sample. Keys include topASNs, topCountries, topHosts, topIPs, topJA3Hashes, topJA4s, topPaths, topUserAgents.
- `requests_by_score` (`bot-management-zone-feedback-list.response.200.requests_by_score`; map of integer, required) — Map of bot scores (1-99) to request counts. Sum must equal `requests`.
- `requests_by_score_src` (`bot-management-zone-feedback-list.response.200.requests_by_score_src`; map of integer, required) — Map of score source to request counts. Sum must equal `requests`.
- `type` (`bot-management-zone-feedback-list.response.200.type`; string, required) — Type of feedback report.
  - one of `"false_positive"`, `"false_negative"` · example: `"false_positive"`
- `created_at` (`bot-management-zone-feedback-list.response.200.created_at`; string, optional)
  - format: `date-time`
- `subtype` (`bot-management-zone-feedback-list.response.200.subtype`; string, optional)

### 4XX

Feedback list failure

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

- `errors` (`bot-management-zone-feedback-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`bot-management-zone-feedback-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`bot-management-zone-feedback-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`bot-management-zone-feedback-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/bot-management/feedback/methods/list/index.md
