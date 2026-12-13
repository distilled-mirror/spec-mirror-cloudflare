---
title: "Get CVE EPSS history"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get CVE EPSS history

Path: API Reference › Radar › Cves › Epss

`GET /radar/cves/{cve_id}/epss`

URL: `https://api.cloudflare.com/client/v4/radar/cves/{cve_id}/epss`

Retrieves FIRST's EPSS score and percentile for a CVE over time, since FIRST's history starts (2021-04-14), updated daily. Rather than a point per day, `scores` has the points where the score or percentile changed: each holds until the next one. `events` marks days FIRST changed every score at once, with a new model or a broad shift.

Accepted token permissions (at least one required): `User Details Write`, `User Details Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `cve_id` (`radar-get-cve-epss.path.cve_id`; string, required) — CVE ID, in any case.
  - pattern: `^CVE-\d{4}-\d{4,}$/i` · example: `"CVE-2021-44228"`

## Query parameters

- `dateRange` (`radar-get-cve-epss.query.dateRange`; string, optional) — Filters the history by a relative range of whole UTC days ending today: `<n>d` for the last n days, today included (up to `364d`; today has no score until FIRST publishes it, see `until`), or `<n>w` for weeks (up to `52w`). Append `control` for the previous period, as in other `dateRange` parameters. Mutually exclusive with `dateStart`/`dateEnd`; without any of them, the whole history is returned.
  - pattern: `^((([1-9]|[1-9][0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-4])[d](control)?)|(([1-9]|[1-4][0-9]|5[0-2])[w](control)?))$` · example: `"28d"`
- `dateStart` (`radar-get-cve-epss.query.dateStart`; string, optional) — The first day of the history, inclusive, as `YYYY-MM-DD` in UTC. Defaults to the start of the history.
  - format: `date` · example: `"2025-01-01"`
- `dateEnd` (`radar-get-cve-epss.query.dateEnd`; string, optional) — The last day of the history, inclusive, as `YYYY-MM-DD` in UTC. Defaults to the latest day.
  - format: `date` · example: `"2025-12-31"`
- `format` (`radar-get-cve-epss.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"json"`

## Code samples

### cf CLI

```cf
cf radar cves epss get <cve-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/cves/$CVE_ID/epss \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "cveId": "CVE-2024-3400",
    "events": [
      {
        "changed": 0.5,
        "date": "2025-03-17T00:00:00Z",
        "model": "v2025.03.14",
        "type": "MODEL"
      }
    ],
    "scores": [
      {
        "date": "2024-04-13T00:00:00Z",
        "percentile": 0.99953,
        "score": 0.94358
      }
    ],
    "until": "2026-11-26T00:00:00Z"
  },
  "success": true
}
```

- `result` (`radar-get-cve-epss.response.200.result`; object, required)
  - `cveId` (`radar-get-cve-epss.response.200.result.cveId`; string, required) — The CVE ID.
    - example: `"CVE-2024-3400"`
  - `events` (`radar-get-cve-epss.response.200.result.events`; array of object, required) — Days in the range when FIRST changed all scores at once, oldest first.
    - `date` (`radar-get-cve-epss.response.200.result.events.date`; string, required) — The day, `YYYY-MM-DD`.
      - example: `"2025-03-17T00:00:00Z"`
    - `type` (`radar-get-cve-epss.response.200.result.events.type`; string, required) — `MODEL`: FIRST released a new model. `SHIFT`: at least a quarter of all scores changed that day.
      - one of `"MODEL"`, `"SHIFT"`
    - `changed` (`radar-get-cve-epss.response.200.result.events.changed`; number, optional) — The share of scored CVEs whose score changed from the day before, 0 to 1; `SHIFT` only.
      - example: `0.5`
    - `model` (`radar-get-cve-epss.response.200.result.events.model`; string, optional) — The new model's version, as FIRST names it; `MODEL` only.
      - example: `"v2025.03.14"`
  - `scores` (`radar-get-cve-epss.response.200.result.scores`; array of object, required) — Points where the score or percentile changed, oldest first. Each holds from its `date` until the next point, or `until` for the last, so draw them as steps. The first is the one in effect at `dateStart`, dated `dateStart`. Empty for CVEs FIRST never scored.
    - `date` (`radar-get-cve-epss.response.200.result.scores.date`; string, required) — The day the score and percentile took effect, `YYYY-MM-DD`.
      - example: `"2024-04-13T00:00:00Z"`
    - `percentile` (`radar-get-cve-epss.response.200.result.scores.percentile`; number, required, nullable) — Share of scored CVEs with the same score or lower, 0 to 1, within 0.01 until the next point. `null` before FIRST published percentiles, or with a `null` score.
      - maximum: `1` · minimum: `0` · example: `0.99953`
    - `score` (`radar-get-cve-epss.response.200.result.scores.score`; number, required, nullable) — Probability of exploitation in the next 30 days, 0 to 1. `null` from a day FIRST stopped scoring the CVE.
      - maximum: `1` · minimum: `0` · example: `0.94358`
  - `until` (`radar-get-cve-epss.response.200.result.until`; string, required, nullable) — The last day the history covers, `YYYY-MM-DD`: FIRST's latest file applied in the range. `null` before the history starts.
    - example: `"2026-11-26T00:00:00Z"`
- `success` (`radar-get-cve-epss.response.200.success`; boolean, required)
  - example: `true`

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`radar-get-cve-epss.response.400.errors`; array of object, required)
  - `message` (`radar-get-cve-epss.response.400.errors.message`; string, required)
- `result` (`radar-get-cve-epss.response.400.result`; object, required)
- `success` (`radar-get-cve-epss.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/cves/epss/methods/get/index.md
