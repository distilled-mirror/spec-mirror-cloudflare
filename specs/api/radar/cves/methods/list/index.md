---
title: "List CVEs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List CVEs

Path: API Reference › Radar › Cves

`GET /radar/cves`

URL: `https://api.cloudflare.com/client/v4/radar/cves`

Retrieves CVEs, newest first by default, from the CVE List and NVD, with CISA KEV entries. Filters work as in the CVE stats, plus a lead CVSS score range and a published date range. `totalCount` is how many CVEs match.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `query` (`radar-get-cves.query.query`; string, optional) — Searches CVEs. An ID, its start or its number (`CVE-2021-44228`, `2021-442`, `44228`) match by ID, and a year (`2021`) matches its IDs; other text matches the title, description, products and weaknesses, up to the 50 best matches, before the filters and sort apply.
  - maxLength: `200` · minLength: `2` · example: `"log4j"`
- `severity` (`radar-get-cves.query.severity`; array of string, optional) — Filters results by the severity of the CVE's lead CVSS score. `UNSCORED` is CVEs with no score yet.
  - example: `"CRITICAL"`
- `state` (`radar-get-cves.query.state`; array of string, optional) — Filters results by CVE state. Defaults to `PUBLISHED`, except when grouping by state.
  - example: `"PUBLISHED"`
- `kev` (`radar-get-cves.query.kev`; boolean, optional) — Filters results by whether the CVE is in CISA's Known Exploited Vulnerabilities (KEV) catalog.
  - example: `true`
- `assigner` (`radar-get-cves.query.assigner`; array of string, optional) — Filters results by the name of the CVE Numbering Authority (CNA) that assigned the CVE ID, as in the `assigner` dimension. `UNKNOWN` is CVEs whose CNA NVD doesn't name.
  - example: `"GitHub, Inc."`
- `cvssSource` (`radar-get-cves.query.cvssSource`; array of string, optional) — Filters results by the name of the organization that gave the CVE's lead CVSS score, as in the `cvss_source` dimension. `UNSCORED` is CVEs with no score yet.
  - example: `"NIST"`
- `scoreMin` (`radar-get-cves.query.scoreMin`; number, optional) — Filters CVEs whose lead CVSS score is at least this, from 0 to 10. Leaves out unscored CVEs.
  - maximum: `10` · minimum: `0` · example: `8`
- `scoreMax` (`radar-get-cves.query.scoreMax`; number, optional) — Filters CVEs whose lead CVSS score is at most this, from 0 to 10. Leaves out unscored CVEs.
  - maximum: `10` · minimum: `0` · example: `10`
- `dateRange` (`radar-get-cves.query.dateRange`; string, optional) — Filters CVEs published in a relative date range ending at the current time: `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`). Mutually exclusive with `dateStart`/`dateEnd`.
  - pattern: `^((([1-9]|[1-9][0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-4])[d](control)?)|(([1-9]|[1-4][0-9]|5[0-2])[w](control)?))$` · example: `"7d"`
- `dateStart` (`radar-get-cves.query.dateStart`; string, optional) — Filters CVEs published at or after this time.
  - format: `date-time` · example: `"2025-01-01T00:00:00Z"`
- `dateEnd` (`radar-get-cves.query.dateEnd`; string, optional) — Filters CVEs published before this time.
  - format: `date-time` · example: `"2026-01-01T00:00:00Z"`
- `sortBy` (`radar-get-cves.query.sortBy`; string, optional) — Sorts CVEs by when they were published or by their lead CVSS score. Sorting by score leaves out unscored CVEs.
  - one of `"PUBLISHED"`, `"SCORE"` · default: `"PUBLISHED"` · example: `"SCORE"`
- `sortOrder` (`radar-get-cves.query.sortOrder`; string, optional) — Sort order.
  - one of `"ASC"`, `"DESC"` · example: `"DESC"`
- `limit` (`radar-get-cves.query.limit`; integer, optional) — Limits the number of CVEs returned, up to 100.
  - default: `20` · example: `20`
- `offset` (`radar-get-cves.query.offset`; integer, optional) — Skips the specified number of CVEs, up to 1,000,000.
  - minimum: `0` · example: `0`
- `format` (`radar-get-cves.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar cves list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/cves \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "cves": [
      {
        "cvssVersion": "4.0",
        "description": "string",
        "fixAvailable": true,
        "id": "CVE-2021-44228",
        "kev": {
          "dateAdded": "2019-08-24"
        },
        "published": "2021-12-10T10:15:09.143Z",
        "score": 10,
        "severity": "CRITICAL",
        "state": "PUBLISHED",
        "title": "string",
        "updated": "2025-02-04T14:25:34.416Z"
      }
    ],
    "totalCount": 1820
  },
  "success": true
}
```

- `result` (`radar-get-cves.response.200.result`; object, required)
  - `cves` (`radar-get-cves.response.200.result.cves`; array of object, required) — A page of CVEs, sorted as requested.
    - `description` (`radar-get-cves.response.200.result.cves.description`; string, required) — The CNA's description, in English.
    - `id` (`radar-get-cves.response.200.result.cves.id`; string, required) — The CVE ID.
      - example: `"CVE-2021-44228"`
    - `published` (`radar-get-cves.response.200.result.cves.published`; string, required) — When the CVE was published.
      - format: `date-time` · example: `"2021-12-10T10:15:09.143Z"`
    - `state` (`radar-get-cves.response.200.result.cves.state`; string, required) — CVE state.
      - one of `"PUBLISHED"`, `"REJECTED"`
    - `updated` (`radar-get-cves.response.200.result.cves.updated`; string, required) — When the CVE was last updated.
      - format: `date-time` · example: `"2025-02-04T14:25:34.416Z"`
    - `cvssVersion` (`radar-get-cves.response.200.result.cves.cvssVersion`; string, optional) — The lead score's CVSS version.
      - one of `"4.0"`, `"3.1"`, `"3.0"`, `"2.0"`
    - `fixAvailable` (`radar-get-cves.response.200.result.cves.fixAvailable`; boolean, optional) — `true` when NVD's analysis shows a fix: a reference tagged `Patch`, or a vulnerable range ending before a fixed version. Left out otherwise.
      - one of `true`
    - `kev` (`radar-get-cves.response.200.result.cves.kev`; object, optional) — CISA's Known Exploited Vulnerabilities entry, when it lists the CVE: the details have the rest.
      - `dateAdded` (`radar-get-cves.response.200.result.cves.kev.dateAdded`; string, required) — When CISA added it to the catalog.
        - format: `date`
    - `score` (`radar-get-cves.response.200.result.cves.score`; number, optional) — The lead CVSS score.
      - maximum: `10` · minimum: `0` · example: `10`
    - `severity` (`radar-get-cves.response.200.result.cves.severity`; string, optional) — Severity of the CVE's lead CVSS score: the best Primary score, else the best. Left out when unscored.
      - one of `"NONE"`, `"LOW"`, `"MEDIUM"`, `"HIGH"`, `"CRITICAL"` · example: `"CRITICAL"`
    - `title` (`radar-get-cves.response.200.result.cves.title`; string, optional) — The CNA's title; many CVEs have none.
  - `totalCount` (`radar-get-cves.response.200.result.totalCount`; integer, required) — CVEs matching the query and filters, read with the page in one snapshot. With the same filters and dates, it matches the CVE stats.
    - example: `1820`
- `success` (`radar-get-cves.response.200.success`; boolean, required)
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

- `errors` (`radar-get-cves.response.400.errors`; array of object, required)
  - `message` (`radar-get-cves.response.400.errors.message`; string, required)
- `result` (`radar-get-cves.response.400.result`; object, required)
- `success` (`radar-get-cves.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/cves/methods/list/index.md
