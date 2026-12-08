---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: List CVEs
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Radar](https://developers.cloudflare.com/api/resources/radar)

[Cves](https://developers.cloudflare.com/api/resources/radar/subresources/cves)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# List CVEs

GET/radar/cves

Retrieves CVEs, newest first by default, from the CVE List and NVD, with CISA KEV entries. Filters work as in the CVE stats, plus a lead CVSS score range and a published date range. `totalCount` is how many CVEs match.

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

##### Q uery ParametersExpand Collapse

assigner: optional array of string

Filters results by the name of the CVE Numbering Authority (CNA) that assigned the CVE ID, as in the `assigner` dimension. `UNKNOWN` is CVEs whose CNA NVD doesn’t name.

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20assigner%20%3E%20(schema)>)

cvssSource: optional array of string

Filters results by the name of the organization that gave the CVE’s lead CVSS score, as in the `cvss_source` dimension. `UNSCORED` is CVEs with no score yet.

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20cvssSource%20%3E%20(schema)>)

dateEnd: optional string

Filters CVEs published before this time.

formatdate-time

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20dateEnd%20%3E%20(schema)>)

dateRange: optional string

Filters CVEs published in a relative date range ending at the current time: `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`). Mutually exclusive with `dateStart`/`dateEnd`.

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20dateRange%20%3E%20(schema)>)

dateStart: optional string

Filters CVEs published at or after this time.

formatdate-time

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20dateStart%20%3E%20(schema)>)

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

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20format%20%3E%20(schema)>)

kev: optional boolean

Filters results by whether the CVE is in CISA’s Known Exploited Vulnerabilities (KEV) catalog.

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20kev%20%3E%20(schema)>)

limit: optional number

Limits the number of CVEs returned, up to 100.

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20limit%20%3E%20(schema)>)

offset: optional number

Skips the specified number of CVEs, up to 1,000,000.

minimum0

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20offset%20%3E%20(schema)>)

query: optional string

Searches CVEs. An ID, its start or its number (`CVE-2021-44228`, `2021-442`, `44228`) match by ID, and a year (`2021`) matches its IDs; other text matches the title, description, products and weaknesses, up to the 50 best matches, before the filters and sort apply.

maxLength200

minLength2

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20query%20%3E%20(schema)>)

scoreMax: optional number

Filters CVEs whose lead CVSS score is at most this, from 0 to 10. Leaves out unscored CVEs.

maximum10

minimum0

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20scoreMax%20%3E%20(schema)>)

scoreMin: optional number

Filters CVEs whose lead CVSS score is at least this, from 0 to 10. Leaves out unscored CVEs.

maximum10

minimum0

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20scoreMin%20%3E%20(schema)>)

<details>

<summary>

severity: optional array of "CRITICAL" or "HIGH" or "MEDIUM" or 3 more

Filters results by the severity of the CVE’s lead CVSS score. <code>UNSCORED</code> is CVEs with no score yet.

</summary>

One of the following:

"CRITICAL"

<a href="#">Link to this property</a>

"HIGH"

<a href="#">Link to this property</a>

"MEDIUM"

<a href="#">Link to this property</a>

"LOW"

<a href="#">Link to this property</a>

"NONE"

<a href="#">Link to this property</a>

"UNSCORED"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20severity%20%3E%20(schema)>)

<details>

<summary>

sortBy: optional "PUBLISHED" or "SCORE"

Sorts CVEs by when they were published or by their lead CVSS score. Sorting by score leaves out unscored CVEs.

</summary>

One of the following:

"PUBLISHED"

<a href="#">Link to this property</a>

"SCORE"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20sortBy%20%3E%20(schema)>)

<details>

<summary>

sortOrder: optional "ASC" or "DESC"

Sort order.

</summary>

One of the following:

"ASC"

<a href="#">Link to this property</a>

"DESC"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20sortOrder%20%3E%20(schema)>)

<details>

<summary>

state: optional array of "PUBLISHED" or "REJECTED"

Filters results by CVE state. Defaults to <code>PUBLISHED</code>, except when grouping by state.

</summary>

One of the following:

"PUBLISHED"

<a href="#">Link to this property</a>

"REJECTED"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20state%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

result: object { cves, totalCount }

</summary>

<details>

<summary>

cves: array of object { id, description, published, 8 more }

A page of CVEs, sorted as requested.

</summary>

id: string

The CVE ID.

<a href="#">Link to this property</a>

description: string

The CNA’s description, in English.

<a href="#">Link to this property</a>

published: string

When the CVE was published.

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

state: "PUBLISHED" or "REJECTED"

CVE state.

</summary>

One of the following:

"PUBLISHED"

<a href="#">Link to this property</a>

"REJECTED"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

updated: string

When the CVE was last updated.

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

cvssVersion: optional "4.0" or "3.1" or "3.0" or "2.0"

The lead score’s CVSS version.

</summary>

One of the following:

"4.0"

<a href="#">Link to this property</a>

"3.1"

<a href="#">Link to this property</a>

"3.0"

<a href="#">Link to this property</a>

"2.0"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

fixAvailable: optional true

<code>true</code> when NVD’s analysis shows a fix: a reference tagged <code>Patch</code>, or a vulnerable range ending before a fixed version. Left out otherwise.

<a href="#">Link to this property</a>

<details>

<summary>

kev: optional object { dateAdded }

CISA’s Known Exploited Vulnerabilities entry, when it lists the CVE: the details have the rest.

</summary>

dateAdded: string

When CISA added it to the catalog.

formatdate

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

score: optional number

The lead CVSS score.

maximum10

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

severity: optional "NONE" or "LOW" or "MEDIUM" or 2 more

Severity of the CVE’s lead CVSS score: the best Primary score, else the best. Left out when unscored.

</summary>

One of the following:

"NONE"

<a href="#">Link to this property</a>

"LOW"

<a href="#">Link to this property</a>

"MEDIUM"

<a href="#">Link to this property</a>

"HIGH"

<a href="#">Link to this property</a>

"CRITICAL"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

title: optional string

The CNA’s title; many CVEs have none.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

totalCount: number

CVEs matching the query and filters, read with the page in one snapshot. With the same filters and dates, it matches the CVE stats.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: boolean

[Link to this property](#)%20radar.cves%20%3E%20(method)%20list%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### List CVEs

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/radar/cves \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

200 example

```
{
  "result": {
    "cves": [
      {
        "id": "CVE-2021-44228",
        "description": "description",
        "published": "2021-12-10T10:15:09.143Z",
        "state": "PUBLISHED",
        "updated": "2025-02-04T14:25:34.416Z",
        "cvssVersion": "4.0",
        "fixAvailable": true,
        "kev": {
          "dateAdded": "2019-12-27"
        },
        "score": 10,
        "severity": "CRITICAL",
        "title": "title"
      }
    ],
    "totalCount": 1820
  },
  "success": true
}
```

##### Returns Examples

200 example

```
{
  "result": {
    "cves": [
      {
        "id": "CVE-2021-44228",
        "description": "description",
        "published": "2021-12-10T10:15:09.143Z",
        "state": "PUBLISHED",
        "updated": "2025-02-04T14:25:34.416Z",
        "cvssVersion": "4.0",
        "fixAvailable": true,
        "kev": {
          "dateAdded": "2019-12-27"
        },
        "score": 10,
        "severity": "CRITICAL",
        "title": "title"
      }
    ],
    "totalCount": 1820
  },
  "success": true
}
```