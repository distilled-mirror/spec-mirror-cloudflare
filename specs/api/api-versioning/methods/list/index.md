---
title: "List API release calendar"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List API release calendar

Path: API Reference › API Versioning

`GET /versions/calendar`

URL: `https://api.cloudflare.com/client/v4/versions/calendar`

Returns the release calendar for the Cloudflare API versioning system. Each entry contains a date, train name, and composite version tag that clients use in the `api-version` request header. Releases are grouped into named trains; new trains occur roughly every six months but may happen more frequently when a specific need arises. A release is listed from its release date (UTC); future releases are not advertised. Requests that omit the `api-version` header fall back to the earliest release on the calendar. The list grows by one entry with each release (roughly monthly), and the `rolling` entry moves to the newest release.

## Code samples

### cf CLI

```cf
cf api-versioning list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/versions/calendar \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Release calendar response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "train": "epoch",
      "version": "2026-10-01.epoch",
      "version_date": "2026-10-01"
    },
    {
      "train": "epoch",
      "version": "2026-11-01.epoch",
      "version_date": "2026-11-01"
    },
    {
      "train": "epoch",
      "version": "2026-12-01.epoch",
      "version_date": "2026-12-01"
    },
    {
      "train": "rolling",
      "version": "2026-12-01.rolling",
      "version_date": "2026-12-01"
    }
  ],
  "success": true
}
```

Headers:

- `cache-control` (`api-versioning-release-calendar.response.200.header.cache-control`; string, optional) — Caching directive for the response.
  - example: `"public, max-age=300"`

Body:

- `errors` (`api-versioning-release-calendar.response.200.errors`; array of object, required) — Errors encountered while processing the request. Empty on success.
  - example: `[]`
- `messages` (`api-versioning-release-calendar.response.200.messages`; array of object, required) — Informational messages about the request.
  - example: `[]`
- `success` (`api-versioning-release-calendar.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-versioning-release-calendar.response.200.result`; array of object, required) — Released versions in ascending date order, followed by one `rolling` entry dated at the newest release.
  - `train` (`api-versioning-release-calendar.response.200.result.train`; string, required) — The train name for this release. New trains occur roughly every six months but may happen more frequently when a specific need arises. Unversioned requests fall back to the earliest release on the calendar.
    - example: `"epoch"`
  - `version` (`api-versioning-release-calendar.response.200.result.version`; string, required) — The composite version tag (`YYYY-MM-DD.train`) used in the `api-version` request header.
    - example: `"2026-10-01.epoch"`
  - `version_date` (`api-versioning-release-calendar.response.200.result.version_date`; string, required) — The release date in `YYYY-MM-DD` format. All releases land on the first day of the month.
    - format: `date` · example: `"2026-10-01"`

### 4XX

Release calendar response failure.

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

- `errors` (`api-versioning-release-calendar.response.4XX.errors`; array of object, required) — Errors that caused the request to fail. Contains at least one entry.
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-versioning-release-calendar.response.4XX.messages`; array of object, required) — Informational messages about the request.
  - example: `[]`
- `result` (`api-versioning-release-calendar.response.4XX.result`; object, required, nullable) — Always `null` on failure.
  - one of `null`
- `success` (`api-versioning-release-calendar.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

Release calendar server error, for example when no release has happened yet or an internal error occurred.

#### Example

```json
{
  "errors": [
    {
      "code": 10007,
      "message": "Internal server error"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`api-versioning-release-calendar.response.5XX.errors`; array of object, required) — Errors that caused the request to fail. Contains at least one entry.
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-versioning-release-calendar.response.5XX.messages`; array of object, required) — Informational messages about the request.
  - example: `[]`
- `result` (`api-versioning-release-calendar.response.5XX.result`; object, required, nullable) — Always `null` on failure.
  - one of `null`
- `success` (`api-versioning-release-calendar.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-versioning/methods/list/index.md
