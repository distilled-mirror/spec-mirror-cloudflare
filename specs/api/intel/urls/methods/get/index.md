---
title: "Get URL Intelligence"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get URL Intelligence

Path: API Reference › Intel › URLs

`GET /accounts/{account_id}/intel/url`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/url`

Gets security information about a URL, including content categories and risk types. The URL must be provided as a query parameter.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`url-intelligence-get-url-intelligence.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `url` (`url-intelligence-get-url-intelligence.query.url`; string, required) — The URL to look up.
  - example: `"https://example.com/path"`

## Code samples

### cf CLI

```cf
cf intel urls get \
    --url <url>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/url \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "url=$URL"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const url = await client.intel.urls.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  url: 'url',
});

console.log(url.content_categories);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
url = client.intel.urls.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    url="url",
)
print(url.content_categories)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/intel"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  url, err := client.Intel.URLs.Get(context.TODO(), intel.URLGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    URL: cloudflare.F("url"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", url.ContentCategories)
}

```

## Responses

### 200

Get URL Intelligence response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "content_categories": [
      {
        "id": 155,
        "name": "Technology",
        "source_id": 1,
        "super_category_id": 26
      }
    ],
    "full_url": "https://example.com/path",
    "hostname": "example.com",
    "risk_type": [],
    "url_path": "/path"
  }
}
```

- `errors` (`url-intelligence-get-url-intelligence.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`url-intelligence-get-url-intelligence.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`url-intelligence-get-url-intelligence.response.200.errors.message`; string, required)
  - `documentation_url` (`url-intelligence-get-url-intelligence.response.200.errors.documentation_url`; string, optional)
  - `source` (`url-intelligence-get-url-intelligence.response.200.errors.source`; object, optional)
    - `pointer` (`url-intelligence-get-url-intelligence.response.200.errors.source.pointer`; string, optional)
- `messages` (`url-intelligence-get-url-intelligence.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`url-intelligence-get-url-intelligence.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`url-intelligence-get-url-intelligence.response.200.messages.message`; string, required)
  - `documentation_url` (`url-intelligence-get-url-intelligence.response.200.messages.documentation_url`; string, optional)
  - `source` (`url-intelligence-get-url-intelligence.response.200.messages.source`; object, optional)
    - `pointer` (`url-intelligence-get-url-intelligence.response.200.messages.source.pointer`; string, optional)
- `success` (`url-intelligence-get-url-intelligence.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`url-intelligence-get-url-intelligence.response.200.result`; object, optional)
  - `content_categories` (`url-intelligence-get-url-intelligence.response.200.result.content_categories`; array of object, required) — Content categories associated with this URL.
    - example: `[{"id":155,"name":"Technology","source_id":1,"super_category_id":26}]`
    - `id` (`url-intelligence-get-url-intelligence.response.200.result.content_categories.id`; integer, optional)
    - `name` (`url-intelligence-get-url-intelligence.response.200.result.content_categories.name`; string, optional)
    - `source_id` (`url-intelligence-get-url-intelligence.response.200.result.content_categories.source_id`; integer, optional)
    - `super_category_id` (`url-intelligence-get-url-intelligence.response.200.result.content_categories.super_category_id`; integer, optional)
  - `full_url` (`url-intelligence-get-url-intelligence.response.200.result.full_url`; string, required) — The full URL that was looked up.
    - example: `"https://example.com/path"`
  - `hostname` (`url-intelligence-get-url-intelligence.response.200.result.hostname`; string, required) — The hostname of the URL.
    - example: `"example.com"`
  - `risk_type` (`url-intelligence-get-url-intelligence.response.200.result.risk_type`; array of object, required) — Security risk types associated with this URL.
    - example: `[]`
    - `id` (`url-intelligence-get-url-intelligence.response.200.result.risk_type.id`; integer, optional)
    - `name` (`url-intelligence-get-url-intelligence.response.200.result.risk_type.name`; string, optional)
    - `source_id` (`url-intelligence-get-url-intelligence.response.200.result.risk_type.source_id`; integer, optional)
    - `super_category_id` (`url-intelligence-get-url-intelligence.response.200.result.risk_type.super_category_id`; integer, optional)
  - `url_path` (`url-intelligence-get-url-intelligence.response.200.result.url_path`; string, required) — The path component of the URL.
    - example: `"/path"`

### 4XX

Get URL Intelligence response failure.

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
  "success": false,
  "result": null
}
```

- `errors` (`url-intelligence-get-url-intelligence.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`url-intelligence-get-url-intelligence.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`url-intelligence-get-url-intelligence.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`url-intelligence-get-url-intelligence.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/intel/urls/methods/get/index.md
