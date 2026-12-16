---
title: "Search URL scans"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search URL scans

Path: API Reference › URL Scanner › Scans

`GET /accounts/{account_id}/urlscanner/v2/search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/urlscanner/v2/search`

Use a subset of ElasticSearch Query syntax to filter scans. Some example queries:<br/> <br/>- 'path:"/bundles/jquery.js"': Searches for scans who requested resources with the given path.<br/>- 'page.asn:AS24940 AND hash:xxx': Websites hosted in AS24940 where a resource with the given hash was downloaded.<br/>- 'page.domain:microsoft* AND verdicts.malicious:true AND NOT page.domain:microsoft.com': malicious scans whose hostname starts with "microsoft".<br/>- 'apikey:me AND date:[2025-01 TO 2025-02]': my scans from 2025 January to 2025 February.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `URL Scanner Write`, `URL Scanner Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`urlscanner-search-scans-v2.path.account_id`; string, required) — Account ID.

## Query parameters

- `size` (`urlscanner-search-scans-v2.query.size`; integer, optional) — Limit the number of objects in the response.
  - example: `100`
- `q` (`urlscanner-search-scans-v2.query.q`; string, optional) — Filter scans

## Code samples

### cf CLI

```cf
cf url-scanner scans list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/urlscanner/v2/search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const scans = await client.urlScanner.scans.list({ account_id: 'account_id' });

console.log(scans.results);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
scans = client.url_scanner.scans.list(
    account_id="account_id",
)
print(scans.results)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/url_scanner"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  scans, err := client.URLScanner.Scans.List(context.TODO(), url_scanner.ScanListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", scans.Results)
}

```

## Responses

### 200

Search results

#### Example

```json
{
  "results": [
    {
      "_id": "9626f773-9ffb-4cfb-89d3-30b120fc8011",
      "page": {
        "asn": "AS15133",
        "country": "US",
        "ip": "93.184.215.14",
        "url": "https://example.com"
      },
      "result": "https://radar.clouflare.com/scan/9626f773-9ffb-4cfb-89d3-30b120fc8011",
      "stats": {
        "dataLength": 2512,
        "requests": 2,
        "uniqCountries": 1,
        "uniqIPs": 1
      },
      "task": {
        "time": "2024-09-30T23:54:02.881000+00:00",
        "url": "https://example.com",
        "uuid": "9626f773-9ffb-4cfb-89d3-30b120fc8011",
        "visibility": "public"
      },
      "verdicts": {
        "malicious": true
      }
    }
  ]
}
```

- `results` (`urlscanner-search-scans-v2.response.200.results`; array of object, required)
  - `_id` (`urlscanner-search-scans-v2.response.200.results._id`; string, required)
    - example: `"9626f773-9ffb-4cfb-89d3-30b120fc8011"`
  - `page` (`urlscanner-search-scans-v2.response.200.results.page`; object, required)
    - `asn` (`urlscanner-search-scans-v2.response.200.results.page.asn`; string, required)
      - example: `"AS15133"`
    - `country` (`urlscanner-search-scans-v2.response.200.results.page.country`; string, required)
      - example: `"US"`
    - `ip` (`urlscanner-search-scans-v2.response.200.results.page.ip`; string, required)
      - example: `"93.184.215.14"`
    - `url` (`urlscanner-search-scans-v2.response.200.results.page.url`; string, required)
      - example: `"https://example.com"`
  - `result` (`urlscanner-search-scans-v2.response.200.results.result`; string, required)
    - example: `"https://radar.clouflare.com/scan/9626f773-9ffb-4cfb-89d3-30b120fc8011"`
  - `stats` (`urlscanner-search-scans-v2.response.200.results.stats`; object, required)
    - `dataLength` (`urlscanner-search-scans-v2.response.200.results.stats.dataLength`; number, required)
      - example: `2512`
    - `requests` (`urlscanner-search-scans-v2.response.200.results.stats.requests`; number, required)
      - example: `2`
    - `uniqCountries` (`urlscanner-search-scans-v2.response.200.results.stats.uniqCountries`; number, required)
      - example: `1`
    - `uniqIPs` (`urlscanner-search-scans-v2.response.200.results.stats.uniqIPs`; number, required)
      - example: `1`
  - `task` (`urlscanner-search-scans-v2.response.200.results.task`; object, required)
    - `time` (`urlscanner-search-scans-v2.response.200.results.task.time`; string, required)
      - example: `"2024-09-30T23:54:02.881000+00:00"`
    - `url` (`urlscanner-search-scans-v2.response.200.results.task.url`; string, required)
      - example: `"https://example.com"`
    - `uuid` (`urlscanner-search-scans-v2.response.200.results.task.uuid`; string, required)
      - example: `"9626f773-9ffb-4cfb-89d3-30b120fc8011"`
    - `visibility` (`urlscanner-search-scans-v2.response.200.results.task.visibility`; string, required)
      - example: `"public"`
  - `verdicts` (`urlscanner-search-scans-v2.response.200.results.verdicts`; object, required)
    - `malicious` (`urlscanner-search-scans-v2.response.200.results.verdicts.malicious`; boolean, required)

### 400

Invalid input.

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "status": 400,
      "title": "Invalid url"
    }
  ],
  "message": "string",
  "status": 400
}
```

- `errors` (`urlscanner-search-scans-v2.response.400.errors`; array of object, required)
  - `detail` (`urlscanner-search-scans-v2.response.400.errors.detail`; string, required)
  - `status` (`urlscanner-search-scans-v2.response.400.errors.status`; integer, required) — Status code.
    - example: `400`
  - `title` (`urlscanner-search-scans-v2.response.400.errors.title`; string, required)
    - example: `"Invalid url"`
- `message` (`urlscanner-search-scans-v2.response.400.message`; string, required)
- `status` (`urlscanner-search-scans-v2.response.400.status`; integer, required) — Status code.
  - example: `400`


Source: https://docs.cf-api-docs.workers.dev/api/url-scanner/scans/methods/list/index.md
