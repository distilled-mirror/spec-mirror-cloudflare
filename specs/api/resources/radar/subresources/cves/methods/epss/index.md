---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Get CVE EPSS history
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Radar](https://developers.cloudflare.com/api/resources/radar)

[Cves](https://developers.cloudflare.com/api/resources/radar/subresources/cves)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Get CVE EPSS history

GET/radar/cves/{cve\_id}/epss

Retrieves FIRST’s EPSS score and percentile for a CVE over time, since FIRST’s history starts (2021-04-14), updated daily. Rather than a point per day, `scores` has the points where the score or percentile changed: each holds until the next one. `events` marks days FIRST changed every score at once, with a new model or a broad shift.

##### Security

<details>

<summary>API Token</summary>



The preferred authorization scheme for interacting with the Cloudflare API. <a href="https://developers.cloudflare.com/fundamentals/api/get-started/create-token/">Create a token</a>.

**Example:**<code>Authorization: Bearer Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY</code>

</details>

<details>

<summary>API Email + API Key</summary>



The previous authorization scheme for interacting with the Cloudflare API, used in conjunction with a Global API key.

**Example:**<code>X-Auth-Email: user@example.com</code>

The previous authorization scheme for interacting with the Cloudflare API. When possible, use API tokens instead of Global API keys.

**Example:**<code>X-Auth-Key: 144c9defac04969c7bfad8efaa8ea194</code>

</details>

##### Accepted Permissions (at least one required)

`User Details Write` `User Details Read`

##### P ath ParametersExpand Collapse

cve\_id: string

CVE ID, in any case.

[Link to this property](#)%20radar.cves%20%3E%20(method)%20epss%20%3E%20(params)%20default%20%3E%20(param)%20cve_id%20%3E%20(schema)>)

##### Q uery ParametersExpand Collapse

dateEnd: optional string

The last day of the history, inclusive, as `YYYY-MM-DD` in UTC. Defaults to the latest day.

formatdate

[Link to this property](#)%20radar.cves%20%3E%20(method)%20epss%20%3E%20(params)%20default%20%3E%20(param)%20dateEnd%20%3E%20(schema)>)

dateRange: optional string

Filters the history by a relative range of whole UTC days ending today: `<n>d` for the last n days, today included (up to `364d`; today has no score until FIRST publishes it, see `until`), or `<n>w` for weeks (up to `52w`). Append `control` for the previous period, as in other `dateRange` parameters. Mutually exclusive with `dateStart`/`dateEnd`; without any of them, the whole history is returned.

[Link to this property](#)%20radar.cves%20%3E%20(method)%20epss%20%3E%20(params)%20default%20%3E%20(param)%20dateRange%20%3E%20(schema)>)

dateStart: optional string

The first day of the history, inclusive, as `YYYY-MM-DD` in UTC. Defaults to the start of the history.

formatdate

[Link to this property](#)%20radar.cves%20%3E%20(method)%20epss%20%3E%20(params)%20default%20%3E%20(param)%20dateStart%20%3E%20(schema)>)

<details>

<summary>

format: optional "JSON" or "CSV"

Format in which results will be returned.

</summary>

One of the following:

"JSON"

<a href="#">Link to this property</a>

"CSV"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves%20%3E%20(method)%20epss%20%3E%20(params)%20default%20%3E%20(param)%20format%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

result: object { cveId, events, scores, until }

</summary>

cveId: string

The CVE ID.

<a href="#">Link to this property</a>

<details>

<summary>

events: array of object { date, type, changed, model }

Days in the range when FIRST changed all scores at once, oldest first.

</summary>

date: string

The day, <code>YYYY-MM-DD</code>.

<a href="#">Link to this property</a>

<details>

<summary>

type: "MODEL" or "SHIFT"

<code>MODEL</code>: FIRST released a new model. <code>SHIFT</code>: at least a quarter of all scores changed that day.

</summary>

One of the following:

"MODEL"

<a href="#">Link to this property</a>

"SHIFT"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

changed: optional number

The share of scored CVEs whose score changed from the day before, 0 to 1; <code>SHIFT</code> only.

<a href="#">Link to this property</a>

model: optional string

The new model’s version, as FIRST names it; <code>MODEL</code> only.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

scores: array of object { date, percentile, score }

Points where the score or percentile changed, oldest first. Each holds from its <code>date</code> until the next point, or <code>until</code> for the last, so draw them as steps. The first is the one in effect at <code>dateStart</code>, dated <code>dateStart</code>. Empty for CVEs FIRST never scored.

</summary>

date: string

The day the score and percentile took effect, <code>YYYY-MM-DD</code>.

<a href="#">Link to this property</a>

percentile: number

Share of scored CVEs with the same score or lower, 0 to 1, within 0.01 until the next point. <code>null</code> before FIRST published percentiles, or with a <code>null</code> score.

maximum1

minimum0

<a href="#">Link to this property</a>

score: number

Probability of exploitation in the next 30 days, 0 to 1. <code>null</code> from a day FIRST stopped scoring the CVE.

maximum1

minimum0

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

until: string

The last day the history covers, <code>YYYY-MM-DD</code>: FIRST’s latest file applied in the range. <code>null</code> before the history starts.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves%20%3E%20(method)%20epss%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: boolean

[Link to this property](#)%20radar.cves%20%3E%20(method)%20epss%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### Get CVE EPSS history

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/radar/cves/$CVE_ID/epss \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

200 example

```
{
  "result": {
    "cveId": "CVE-2024-3400",
    "events": [
      {
        "date": "2025-03-17T00:00:00Z",
        "type": "MODEL",
        "changed": 0.5,
        "model": "v2025.03.14"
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

##### Returns Examples

200 example

```
{
  "result": {
    "cveId": "CVE-2024-3400",
    "events": [
      {
        "date": "2025-03-17T00:00:00Z",
        "type": "MODEL",
        "changed": 0.5,
        "model": "v2025.03.14"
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