---
title: "Get account billing usage"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get account billing usage

> **Deprecated.**

Path: API Reference › Billing › Usage

`GET /accounts/{account_id}/billing/usage`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/billing/usage`

Retrieve billing usage analytics for an account. Returns time-series data for all billable product metrics including Stream, Media (Images), Rate Limiting, Load Balancing, Argo, Workers, Workers KV, Image Resizing, and Spectrum.

Accepted token permissions (at least one required): `Billing Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`usage-analytics-get-account-billing-usage.path.account_id`; string, required) — Standard Cloudflare hex account identifier. The API gateway translates this to an internal numeric ID before forwarding to the backend service.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `metrics` (`usage-analytics-get-account-billing-usage.query.metrics`; string, optional) — Comma-separated list of metrics to include in the response. Available metrics depend on the endpoint. Billing usage supports: streamMinutesViewed, rateLimitingRequestsAllowed, loadBalancingQueries, argoAcceleratedBytes, workersRequests, workersKVReads, imageResizingRequests, spectrumBytesTransferred, mediaUniqueTransformations. Stream/media usage supports: streamMinutesViewed.
  - example: `"streamMinutesViewed"`
- `since` (`usage-analytics-get-account-billing-usage.query.since`; string, optional) — Start of the time range for the query (inclusive). ISO 8601 timestamp. Defaults to 6 hours before the current time.
  - format: `date-time` · example: `"2023-09-01T00:00:00Z"`
- `until` (`usage-analytics-get-account-billing-usage.query.until`; string, optional) — End of the time range for the query (inclusive). ISO 8601 timestamp. Defaults to the current time.
  - format: `date-time` · example: `"2023-09-01T06:00:00Z"`
- `time_delta` (`usage-analytics-get-account-billing-usage.query.time_delta`; string, optional) — Time unit to aggregate usage observations into. Data retention is approximately 18 months. The effective number of data points returned depends on the time range and granularity selected. For example, requesting hourly granularity over 18 months could produce up to ~13,000 data points; use the limit parameter to cap results and be aware that responses may be truncated.
  - one of `"hour"`, `"day"`, `"week"`, `"month"`, `"quarter"`, `"year"` · default: `"hour"` · example: `"hour"`
- `limit` (`usage-analytics-get-account-billing-usage.query.limit`; integer, optional) — Maximum number of data points to return. The actual number of results depends on the interaction between the time range (since/until) and time_delta granularity. Results are truncated to this limit without error if the time range produces more data points than the limit allows.
  - maximum: `10000` · minimum: `1` · default: `100` · example: `100`
- `filters` (`usage-analytics-get-account-billing-usage.query.filters`; string, optional) — Filter expressions to apply to the query. Format: field==value. Multiple filters can be combined.
  - example: `""`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billing/usage \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Usage analytics response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "argoAcceleratedBytes": 5000000,
      "imageResizingRequests": 15000,
      "loadBalancingQueries": 10000,
      "mediaUniqueTransformations": 45000,
      "rateLimitingRequestsAllowed": 50000,
      "spectrumBytesTransferred": 8000000,
      "streamMinutesViewed": 125000,
      "ts": 1693526400,
      "workersKVReads": 30000,
      "workersRequests": 200000
    }
  ],
  "success": true
}
```

- `errors` (`usage-analytics-get-account-billing-usage.response.200.errors`; array of object, required) — List of errors, empty on success.
  - `code` (`usage-analytics-get-account-billing-usage.response.200.errors.code`; integer, required) — Error code.
    - example: `10010`
  - `message` (`usage-analytics-get-account-billing-usage.response.200.errors.message`; string, required) — Human-readable error message.
    - example: `"Bad Request"`
- `result` (`usage-analytics-get-account-billing-usage.response.200.result`; array of object, required) — Array of billing usage data points for the requested time range.
  - `argoAcceleratedBytes` (`usage-analytics-get-account-billing-usage.response.200.result.argoAcceleratedBytes`; integer, optional) — Number of Argo accelerated bytes in this time period.
    - format: `int64` · example: `5000000`
  - `imageResizingRequests` (`usage-analytics-get-account-billing-usage.response.200.result.imageResizingRequests`; integer, optional) — Number of Image Resizing requests in this time period.
    - format: `int64` · example: `15000`
  - `loadBalancingQueries` (`usage-analytics-get-account-billing-usage.response.200.result.loadBalancingQueries`; integer, optional) — Number of Load Balancing DNS queries in this time period.
    - format: `int64` · example: `10000`
  - `mediaUniqueTransformations` (`usage-analytics-get-account-billing-usage.response.200.result.mediaUniqueTransformations`; integer, optional) — Number of Media unique image transformations in this time period.
    - format: `int64` · example: `45000`
  - `rateLimitingRequestsAllowed` (`usage-analytics-get-account-billing-usage.response.200.result.rateLimitingRequestsAllowed`; integer, optional) — Number of Rate Limiting requests allowed in this time period.
    - format: `int64` · example: `50000`
  - `spectrumBytesTransferred` (`usage-analytics-get-account-billing-usage.response.200.result.spectrumBytesTransferred`; integer, optional) — Number of Spectrum bytes transferred in this time period.
    - format: `int64` · example: `8000000`
  - `streamMinutesViewed` (`usage-analytics-get-account-billing-usage.response.200.result.streamMinutesViewed`; integer, optional) — Number of Stream billable minutes viewed in this time period.
    - format: `int64` · example: `125000`
  - `ts` (`usage-analytics-get-account-billing-usage.response.200.result.ts`; integer, optional) — Unix timestamp (epoch seconds) for the start of this time period.
    - format: `int64` · example: `1693526400`
  - `workersKVReads` (`usage-analytics-get-account-billing-usage.response.200.result.workersKVReads`; integer, optional) — Number of Workers KV reads in this time period.
    - format: `int64` · example: `30000`
  - `workersRequests` (`usage-analytics-get-account-billing-usage.response.200.result.workersRequests`; integer, optional) — Number of Workers requests in this time period.
    - format: `int64` · example: `200000`
- `success` (`usage-analytics-get-account-billing-usage.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `messages` (`usage-analytics-get-account-billing-usage.response.200.messages`; array of object, optional) — List of informational messages.
  - `code` (`usage-analytics-get-account-billing-usage.response.200.messages.code`; integer, required) — Message code.
    - example: `0`
  - `message` (`usage-analytics-get-account-billing-usage.response.200.messages.message`; string, required) — Human-readable message.
    - example: `""`

### 400

Bad request - invalid parameters or query.

#### Example

```json
{
  "errors": [
    {
      "code": 10010,
      "message": "Bad Request"
    }
  ],
  "messages": [],
  "result": [],
  "success": false
}
```

- `errors` (`usage-analytics-get-account-billing-usage.response.400.errors`; array of object, required) — List of errors.
  - `code` (`usage-analytics-get-account-billing-usage.response.400.errors.code`; integer, required) — Error code.
    - example: `10010`
  - `message` (`usage-analytics-get-account-billing-usage.response.400.errors.message`; string, required) — Human-readable error message.
    - example: `"Bad Request"`
- `success` (`usage-analytics-get-account-billing-usage.response.400.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `messages` (`usage-analytics-get-account-billing-usage.response.400.messages`; array of object, optional) — List of informational messages.
  - `code` (`usage-analytics-get-account-billing-usage.response.400.messages.code`; integer, required) — Message code.
    - example: `0`
  - `message` (`usage-analytics-get-account-billing-usage.response.400.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`usage-analytics-get-account-billing-usage.response.400.result`; array of object, optional, nullable) — Empty array or null on error.
  - example: `[]`

### 401

Authentication required.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "Authentication required"
    }
  ],
  "messages": [],
  "result": [],
  "success": false
}
```

- `errors` (`usage-analytics-get-account-billing-usage.response.401.errors`; array of object, required) — List of errors.
  - `code` (`usage-analytics-get-account-billing-usage.response.401.errors.code`; integer, required) — Error code.
    - example: `10010`
  - `message` (`usage-analytics-get-account-billing-usage.response.401.errors.message`; string, required) — Human-readable error message.
    - example: `"Bad Request"`
- `success` (`usage-analytics-get-account-billing-usage.response.401.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `messages` (`usage-analytics-get-account-billing-usage.response.401.messages`; array of object, optional) — List of informational messages.
  - `code` (`usage-analytics-get-account-billing-usage.response.401.messages.code`; integer, required) — Message code.
    - example: `0`
  - `message` (`usage-analytics-get-account-billing-usage.response.401.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`usage-analytics-get-account-billing-usage.response.401.result`; array of object, optional, nullable) — Empty array or null on error.
  - example: `[]`

### 403

Insufficient permissions to access this resource.

#### Example

```json
{
  "errors": [
    {
      "code": 10001,
      "message": "Forbidden"
    }
  ],
  "messages": [],
  "result": [],
  "success": false
}
```

- `errors` (`usage-analytics-get-account-billing-usage.response.403.errors`; array of object, required) — List of errors.
  - `code` (`usage-analytics-get-account-billing-usage.response.403.errors.code`; integer, required) — Error code.
    - example: `10010`
  - `message` (`usage-analytics-get-account-billing-usage.response.403.errors.message`; string, required) — Human-readable error message.
    - example: `"Bad Request"`
- `success` (`usage-analytics-get-account-billing-usage.response.403.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `messages` (`usage-analytics-get-account-billing-usage.response.403.messages`; array of object, optional) — List of informational messages.
  - `code` (`usage-analytics-get-account-billing-usage.response.403.messages.code`; integer, required) — Message code.
    - example: `0`
  - `message` (`usage-analytics-get-account-billing-usage.response.403.messages.message`; string, required) — Human-readable message.
    - example: `""`
- `result` (`usage-analytics-get-account-billing-usage.response.403.result`; array of object, optional, nullable) — Empty array or null on error.
  - example: `[]`


Source: https://docs.cf-api-docs.workers.dev/api/billing/usage/methods/get/index.md
