---
title: "List Zero Wire briefings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Zero Wire briefings

Path: API Reference › Radar › Zero Wire › Briefings

`GET /radar/zero_wire/briefings`

URL: `https://api.cloudflare.com/client/v4/radar/zero_wire/briefings`

Retrieves Cloudforce One's published Zero Wire vulnerability briefings, latest update first: what each threat is, why it matters and what to do. `totalCount` is how many briefings match the query and filters.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `query` (`radar-get-zero-wire-briefings.query.query`; string, optional) — Searches briefings' text and tags by meaning and keywords, up to the 50 best matches, before the filters apply. They stay in latest-update order.
  - maxLength: `200` · minLength: `2` · example: `"remote code execution in php"`
- `tag` (`radar-get-zero-wire-briefings.query.tag`; array of string, optional) — Filters briefings by topic tag, by name or slug (`Node.js` or `node-js`). Keeps briefings with any of them.
  - example: `"rce"`
- `cve` (`radar-get-zero-wire-briefings.query.cve`; string, optional) — Filters briefings covering this CVE.
  - pattern: `^[Cc][Vv][Ee]-\d{4}-\d{4,}$` · example: `"CVE-2026-1234"`
- `mainAction` (`radar-get-zero-wire-briefings.query.mainAction`; array of string, optional) — Filters briefings by the reader's main action.
  - example: `"PATCH"`
- `limit` (`radar-get-zero-wire-briefings.query.limit`; integer, optional) — Limits the number of briefings returned, up to 100.
  - default: `20` · example: `20`
- `offset` (`radar-get-zero-wire-briefings.query.offset`; integer, optional) — Skips the specified number of objects before fetching the results.
  - minimum: `0` · example: `0`

## Code samples

### cf CLI

```cf
cf radar zero-wire briefings list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/zero_wire/briefings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "briefings": [
      {
        "cves": [
          "CVE-2026-1234"
        ],
        "dateModified": "2026-12-01",
        "datePublished": "2026-12-01",
        "lastReviewed": "2026-12-01",
        "mainAction": "PATCH",
        "mitigationAvailable": true,
        "recommendedAction": "string",
        "risk": "string",
        "slug": "exampleserver-remote-administration-rce",
        "summary": "string",
        "tags": [
          "RCE",
          "ExampleServer"
        ],
        "title": "ExampleServer remote administration RCE"
      }
    ],
    "totalCount": 14
  },
  "success": true
}
```

- `result` (`radar-get-zero-wire-briefings.response.200.result`; object, required)
  - `briefings` (`radar-get-zero-wire-briefings.response.200.result.briefings`; array of object, required) — A page of briefings, latest update first.
    - `cves` (`radar-get-zero-wire-briefings.response.200.result.briefings.cves`; array of string, required) — The CVEs the briefing covers.
      - example: `["CVE-2026-1234"]`
    - `dateModified` (`radar-get-zero-wire-briefings.response.200.result.briefings.dateModified`; string, required) — The latest update, or `lastReviewed` for a briefing without updates. Briefings are sorted by it, newest first.
      - format: `date` · example: `"2026-12-01"`
    - `datePublished` (`radar-get-zero-wire-briefings.response.200.result.briefings.datePublished`; string, required) — The first update, or `lastReviewed` for a briefing without updates.
      - format: `date` · example: `"2026-12-01"`
    - `lastReviewed` (`radar-get-zero-wire-briefings.response.200.result.briefings.lastReviewed`; string, required) — When the evidence was last reviewed.
      - format: `date` · example: `"2026-12-01"`
    - `mitigationAvailable` (`radar-get-zero-wire-briefings.response.200.result.briefings.mitigationAvailable`; boolean, required) — Whether a Cloudflare product mitigates the threat.
    - `recommendedAction` (`radar-get-zero-wire-briefings.response.200.result.briefings.recommendedAction`; string, required) — The recommended action; the details have its steps. Plain text; paragraphs are separated by a blank line.
    - `risk` (`radar-get-zero-wire-briefings.response.200.result.briefings.risk`; string, required) — Why to act. Plain text; paragraphs are separated by a blank line.
    - `slug` (`radar-get-zero-wire-briefings.response.200.result.briefings.slug`; string, required) — The briefing's ID, which never changes once published.
      - example: `"exampleserver-remote-administration-rce"`
    - `summary` (`radar-get-zero-wire-briefings.response.200.result.briefings.summary`; string, required) — The issue and its direct consequence. Plain text; paragraphs are separated by a blank line.
    - `tags` (`radar-get-zero-wire-briefings.response.200.result.briefings.tags`; array of string, required) — Topic tags; the CVEs are in `cves`.
      - example: `["RCE","ExampleServer"]`
    - `title` (`radar-get-zero-wire-briefings.response.200.result.briefings.title`; string, required) — Names the affected product and the issue.
      - example: `"ExampleServer remote administration RCE"`
    - `mainAction` (`radar-get-zero-wire-briefings.response.200.result.briefings.mainAction`; string, optional) — The reader's main action. Left out when the briefing sets none, or one this API doesn't know yet.
      - one of `"PATCH"`, `"ASSESS"`, `"UPDATE"`, `"REVIEW"`
  - `totalCount` (`radar-get-zero-wire-briefings.response.200.result.totalCount`; integer, required) — Briefings matching the query and filters.
    - example: `14`
- `success` (`radar-get-zero-wire-briefings.response.200.success`; boolean, required)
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

- `errors` (`radar-get-zero-wire-briefings.response.400.errors`; array of object, required)
  - `message` (`radar-get-zero-wire-briefings.response.400.errors.message`; string, required)
- `result` (`radar-get-zero-wire-briefings.response.400.result`; object, required)
- `success` (`radar-get-zero-wire-briefings.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/zero-wire/briefings/methods/list/index.md
