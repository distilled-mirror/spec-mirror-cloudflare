---
title: "List risk event clusters for a specific user"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List risk event clusters for a specific user

Path: API Reference › Zero Trust › Risk Scoring › Event Clusters

`GET /accounts/{account_id}/zt_risk_scoring/{user_id}/event_clusters`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zt_risk_scoring/{user_id}/event_clusters`

Lists the risk events of one user, grouped by calendar day in the requested time zone. Each
cluster contains at most 25 events, oldest first. The time range is at most 30 days. The server
reads risk events from at most 180 days before the current time.
Returns 404 when the request reaches a server outside of the configured region of the account.

Accepted token permissions (at least one required): `Zero Trust: PII Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`dlp-risk-score-event-clusters-list-for-user.path.account_id`; string, required) — Cloudflare account tag.
  - example: `"0ee7ea44703746e777422a5a11d797b9"`
- `user_id` (`dlp-risk-score-event-clusters-list-for-user.path.user_id`; string, required) — User ID (UUID v4).
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Query parameters

- `timestamp.between` (`dlp-risk-score-event-clusters-list-for-user.query.timestamp.between`; string, optional) — Time range as <start_seconds>:<end_seconds> in Unix epoch seconds. The default is the last 7 days. The server returns 400 when the range is longer than 30 days.
  - example: `"1789707600:1790312400"`
- `time_zone` (`dlp-risk-score-event-clusters-list-for-user.query.time_zone`; string, optional) — IANA time zone name that sets the calendar day of each cluster.
  - default: `"UTC"` · example: `"America/Chicago"`
- `page` (`dlp-risk-score-event-clusters-list-for-user.query.page`; integer, optional) — Page number, starting at 1.
  - minimum: `1` · default: `1`
- `per_page` (`dlp-risk-score-event-clusters-list-for-user.query.per_page`; integer, optional) — Number of clusters per page. The server uses 10 for a larger value.
  - maximum: `10` · minimum: `1` · default: `10`

## Code samples

### cf CLI

```cf
cf zero-trust risk-scoring event-clusters list \
    --user-id <user-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zt_risk_scoring/$USER_ID/event_clusters \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Risk event clusters for the user.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "clusters": [
      {
        "end_time": "2019-08-24T14:15:22Z",
        "event_count": 0,
        "events": [
          {
            "event_details": {},
            "id": "high_dlp",
            "name": "High number of DLP policies triggered",
            "points": 85,
            "risk_level": "info",
            "timestamp": "2026-04-08T13:48:01Z"
          }
        ],
        "first_event_time": "2019-08-24T14:15:22Z",
        "highest_risk_level": "unset",
        "last_event_time": "2019-08-24T14:15:22Z",
        "points": 0,
        "start_time": "2019-08-24T14:15:22Z"
      }
    ],
    "email": "alice@example.com",
    "last_reset_time": "2019-08-24T14:15:22Z",
    "name": "Alice Johnson",
    "range_event_count": 0,
    "risk_level": "info"
  },
  "result_info": {
    "count": 25,
    "page": 1,
    "per_page": 25,
    "total_count": 2000
  }
}
```

- `errors` (`dlp-risk-score-event-clusters-list-for-user.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-risk-score-event-clusters-list-for-user.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-risk-score-event-clusters-list-for-user.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-risk-score-event-clusters-list-for-user.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-risk-score-event-clusters-list-for-user.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-risk-score-event-clusters-list-for-user.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-risk-score-event-clusters-list-for-user.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-risk-score-event-clusters-list-for-user.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-risk-score-event-clusters-list-for-user.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-risk-score-event-clusters-list-for-user.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-risk-score-event-clusters-list-for-user.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-risk-score-event-clusters-list-for-user.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-risk-score-event-clusters-list-for-user.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-risk-score-event-clusters-list-for-user.response.200.result`; object, optional) — Risk level, last reset time, and daily risk event clusters of one user. The server omits risk_level when no event after the last reset has a recognized level.
  - `clusters` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters`; array of object, required) — Daily risk event clusters on this page.
    - `end_time` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters.end_time`; string, required) — End of the calendar day of the cluster, in the requested time zone.
      - format: `date-time`
    - `event_count` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters.event_count`; integer, required) — Number of events in the cluster.
      - minimum: `0`
    - `events` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters.events`; array of object, required) — At most 25 events of the cluster, oldest first.
      - `id` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters.events.id`; string, required) — ID of the behavior that caused the event.
        - example: `"high_dlp"`
      - `name` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters.events.name`; string, required) — Name of the behavior that caused the event.
        - example: `"High number of DLP policies triggered"`
      - `points` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters.events.points`; integer, required) — Risk score points of a behavior.
        - maximum: `100` · minimum: `1` · example: `85`
      - `risk_level` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters.events.risk_level`; string, required) — Risk level of a behavior or an event.
        - one of `"info"`, `"low"`, `"medium"`, `"high"`
      - `timestamp` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters.events.timestamp`; string, required) — Time of the event.
        - format: `date-time` · example: `"2026-04-08T13:48:01Z"`
      - `event_details` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters.events.event_details`; object, optional) — Details of the event. The fields depend on the behavior. The server omits the field when the details are not valid JSON.
    - `first_event_time` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters.first_event_time`; string, required) — Time of the first event in the cluster.
      - format: `date-time`
    - `highest_risk_level` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters.highest_risk_level`; string, required) — Highest recorded risk level. The value is unset when no event has a recognized level.
      - one of `"unset"`, `"info"`, `"low"`, `"medium"`, `"high"`
    - `last_event_time` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters.last_event_time`; string, required) — Time of the last event in the cluster.
      - format: `date-time`
    - `points` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters.points`; integer, required) — Sum of the points of all events in the cluster.
      - minimum: `0`
    - `start_time` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.clusters.start_time`; string, required) — Start of the calendar day of the cluster, in the requested time zone.
      - format: `date-time`
  - `email` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.email`; string, required) — Email address of the user.
    - example: `"alice@example.com"`
  - `last_reset_time` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.last_reset_time`; string, required, nullable) — Time of the last risk score reset of the user. The value is null when the score was never reset.
    - format: `date-time`
  - `name` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.name`; string, required) — Name of the user.
    - example: `"Alice Johnson"`
  - `range_event_count` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.range_event_count`; integer, required) — Number of events in the requested time range.
    - minimum: `0`
  - `risk_level` (`dlp-risk-score-event-clusters-list-for-user.response.200.result.risk_level`; string, optional) — Risk level of a behavior or an event.
    - one of `"info"`, `"low"`, `"medium"`, `"high"`
- `result_info` (`dlp-risk-score-event-clusters-list-for-user.response.200.result_info`; object, optional) — Pagination information. The server always returns every field.
  - `count` (`dlp-risk-score-event-clusters-list-for-user.response.200.result_info.count`; integer, required) — Number of results on this page.
    - example: `25`
  - `page` (`dlp-risk-score-event-clusters-list-for-user.response.200.result_info.page`; integer, required) — Current page within the paginated list of results.
    - example: `1`
  - `per_page` (`dlp-risk-score-event-clusters-list-for-user.response.200.result_info.per_page`; integer, required) — Number of results per page.
    - example: `25`
  - `total_count` (`dlp-risk-score-event-clusters-list-for-user.response.200.result_info.total_count`; integer, required) — Total number of results that match the request.
    - example: `2000`

### 4XX

Failed to get the risk event clusters for the user.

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

- `errors` (`dlp-risk-score-event-clusters-list-for-user.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-risk-score-event-clusters-list-for-user.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-risk-score-event-clusters-list-for-user.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-risk-score-event-clusters-list-for-user.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/risk-scoring/event-clusters/methods/list/index.md
