---
title: "Get a detected script"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a detected script

Path: API Reference › Client Side Security › Scripts

`GET /zones/{zone_id}/page_shield/scripts/{script_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/page_shield/scripts/{script_id}`

Returns a script detected on the zone by script ID.

Accepted token permissions (at least one required): `Page Shield`, `Domain Page Shield Read`, `Domain Page Shield`, `Page Shield Read`, `Zone Settings Write`, `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`page-shield-get-script.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_id` (`page-shield-get-script.path.script_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf client-side-security scripts get <script-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/page_shield/scripts/$SCRIPT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const script = await client.pageShield.scripts.get('023e105f4ecef8ad9ca31a8372d0c353', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(script.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
script = client.page_shield.scripts.get(
    script_id="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(script.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/page_shield"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  script, err := client.PageShield.Scripts.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    page_shield.ScriptGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", script.ID)
}

```

### Terraform

```terraform
data "cloudflare_page_shield_scripts" "example_page_shield_scripts" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  script_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get a Client-Side Security script response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "added_at": "2021-08-18T10:51:10.09615Z",
    "cryptomining_score": 1,
    "dataflow_score": 1,
    "domain_reported_malicious": false,
    "fetched_at": "string",
    "first_page_url": "blog.cloudflare.com/page",
    "first_seen_at": "2021-08-18T10:51:08Z",
    "hash": "stringstringstringstringstringstringstringstringstringstringstri",
    "host": "blog.cloudflare.com",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "js_integrity_score": 1,
    "last_seen_at": "2021-09-02T09:57:54Z",
    "magecart_score": 1,
    "malicious_domain_categories": [
      "Malware"
    ],
    "malicious_url_categories": [
      "Malware"
    ],
    "malware_score": 1,
    "obfuscation_score": 1,
    "page_urls": [
      "blog.cloudflare.com/page1",
      "blog.cloudflare.com/page2"
    ],
    "url": "https://cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/4.6.0/js/bootstrap.min.js",
    "url_contains_cdn_cgi_path": false,
    "url_reported_malicious": false,
    "versions": [
      {
        "cryptomining_score": 20,
        "fetched_at": "2021-08-18T10:51:08Z",
        "hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b423",
        "js_integrity_score": 2,
        "magecart_score": 10,
        "malware_score": 5
      }
    ]
  }
}
```

- `success` (`page-shield-get-script.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`page-shield-get-script.response.200.result`; object, required)
  - `added_at` (`page-shield-get-script.response.200.result.added_at`; string, required)
    - format: `date-time` · example: `"2021-08-18T10:51:10.09615Z"`
  - `first_seen_at` (`page-shield-get-script.response.200.result.first_seen_at`; string, required)
    - format: `date-time` · example: `"2021-08-18T10:51:08Z"`
  - `host` (`page-shield-get-script.response.200.result.host`; string, required)
    - example: `"blog.cloudflare.com"`
  - `id` (`page-shield-get-script.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `last_seen_at` (`page-shield-get-script.response.200.result.last_seen_at`; string, required)
    - format: `date-time` · example: `"2021-09-02T09:57:54Z"`
  - `url` (`page-shield-get-script.response.200.result.url`; string, required)
    - example: `"https://cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/4.6.0/js/bootstrap.min.js"`
  - `url_contains_cdn_cgi_path` (`page-shield-get-script.response.200.result.url_contains_cdn_cgi_path`; boolean, required)
    - example: `false`
  - `cryptomining_score` (`page-shield-get-script.response.200.result.cryptomining_score`; integer, optional, nullable) — The cryptomining score of the JavaScript content.
    - maximum: `99` · minimum: `1`
  - `dataflow_score` (`page-shield-get-script.response.200.result.dataflow_score`; integer, optional, nullable, deprecated) — The dataflow score of the JavaScript content. This field has been deprecated in favour of js_integrity_score.
    - maximum: `99` · minimum: `1`
  - `domain_reported_malicious` (`page-shield-get-script.response.200.result.domain_reported_malicious`; boolean, optional)
    - example: `false`
  - `fetched_at` (`page-shield-get-script.response.200.result.fetched_at`; string, optional, nullable) — The timestamp of when the script was last fetched.
  - `first_page_url` (`page-shield-get-script.response.200.result.first_page_url`; string, optional)
    - example: `"blog.cloudflare.com/page"`
  - `hash` (`page-shield-get-script.response.200.result.hash`; string, optional, nullable) — The computed hash of the analyzed script.
    - maxLength: `64` · minLength: `64`
  - `js_integrity_score` (`page-shield-get-script.response.200.result.js_integrity_score`; integer, optional, nullable) — The integrity score of the JavaScript content.
    - maximum: `99` · minimum: `1`
  - `magecart_score` (`page-shield-get-script.response.200.result.magecart_score`; integer, optional, nullable) — The magecart score of the JavaScript content.
    - maximum: `99` · minimum: `1`
  - `malicious_domain_categories` (`page-shield-get-script.response.200.result.malicious_domain_categories`; array of string, optional)
    - example: `["Malware"]`
  - `malicious_url_categories` (`page-shield-get-script.response.200.result.malicious_url_categories`; array of string, optional)
    - example: `["Malware"]`
  - `malware_score` (`page-shield-get-script.response.200.result.malware_score`; integer, optional, nullable) — The malware score of the JavaScript content.
    - maximum: `99` · minimum: `1`
  - `obfuscation_score` (`page-shield-get-script.response.200.result.obfuscation_score`; integer, optional, nullable, deprecated) — The obfuscation score of the JavaScript content. This field has been deprecated in favour of js_integrity_score.
    - maximum: `99` · minimum: `1`
  - `page_urls` (`page-shield-get-script.response.200.result.page_urls`; array of string, optional)
    - example: `["blog.cloudflare.com/page1","blog.cloudflare.com/page2"]`
  - `url_reported_malicious` (`page-shield-get-script.response.200.result.url_reported_malicious`; boolean, optional)
    - example: `false`
  - `versions` (`page-shield-get-script.response.200.result.versions`; array of object, optional, nullable)
    - example: `[{"cryptomining_score":20,"fetched_at":"2021-08-18T10:51:08Z","hash":"e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b423","js_integrity_score":2,"magecart_score":10,"malware_score":5}]`
    - `cryptomining_score` (`page-shield-get-script.response.200.result.versions.cryptomining_score`; integer, optional, nullable) — The cryptomining score of the JavaScript content.
      - maximum: `99` · minimum: `1`
    - `dataflow_score` (`page-shield-get-script.response.200.result.versions.dataflow_score`; integer, optional, nullable, deprecated) — The dataflow score of the JavaScript content. This field has been deprecated in favour of js_integrity_score.
      - maximum: `99` · minimum: `1`
    - `fetched_at` (`page-shield-get-script.response.200.result.versions.fetched_at`; string, optional, nullable) — The timestamp of when the script was last fetched.
    - `hash` (`page-shield-get-script.response.200.result.versions.hash`; string, optional, nullable) — The computed hash of the analyzed script.
      - maxLength: `64` · minLength: `64`
    - `js_integrity_score` (`page-shield-get-script.response.200.result.versions.js_integrity_score`; integer, optional, nullable) — The integrity score of the JavaScript content.
      - maximum: `99` · minimum: `1`
    - `magecart_score` (`page-shield-get-script.response.200.result.versions.magecart_score`; integer, optional, nullable) — The magecart score of the JavaScript content.
      - maximum: `99` · minimum: `1`
    - `malware_score` (`page-shield-get-script.response.200.result.versions.malware_score`; integer, optional, nullable) — The malware score of the JavaScript content.
      - maximum: `99` · minimum: `1`
    - `obfuscation_score` (`page-shield-get-script.response.200.result.versions.obfuscation_score`; integer, optional, nullable, deprecated) — The obfuscation score of the JavaScript content. This field has been deprecated in favour of js_integrity_score.
      - maximum: `99` · minimum: `1`
- `errors` (`page-shield-get-script.response.200.errors`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-get-script.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-get-script.response.200.errors.message`; string, required)
- `messages` (`page-shield-get-script.response.200.messages`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-get-script.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-get-script.response.200.messages.message`; string, required)

### 4XX

Get a Client-Side Security script response failure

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

- `errors` (`page-shield-get-script.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`page-shield-get-script.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `messages` (`page-shield-get-script.response.4XX.messages`; array of object, optional)
  - example: `[]`
- `result` (`page-shield-get-script.response.4XX.result`; object, optional, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/client-side-security/scripts/methods/get/index.md
