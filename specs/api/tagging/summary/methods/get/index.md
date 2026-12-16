---
title: "List tag key summary"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List tag key summary

Path: API Reference › Tags › Summary

`GET /accounts/{account_id}/tags/summary`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/tags/summary`

Lists all distinct tag keys and their distinct values across resources in an account.

Accepted token permissions (at least one required): `Tag Write`, `Tag Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`tags-list-key-summary.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · minLength: `32`

## Query parameters

- `cursor` (`tags-list-key-summary.query.cursor`; string, optional) — Cursor for pagination.
  - example: `"eyJhY2NvdW50X2lkIjoxMjM0NTY3ODkwfQ"`

## Code samples

### cf CLI

```cf
cf tags summary get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/tags/summary \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const summaries = await client.resourceTagging.summary.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(summaries);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
summaries = client.resource_tagging.summary.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(summaries)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/resource_tagging"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  summaries, err := client.ResourceTagging.Summary.Get(context.TODO(), resource_tagging.SummaryGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", summaries)
}

```

## Responses

### 200

List tag key summary response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "key": "environment",
      "values": [
        "production",
        "staging"
      ]
    },
    {
      "key": "team",
      "values": [
        "engineering",
        "platform"
      ]
    }
  ],
  "result_info": {
    "count": 20,
    "cursor": "eyJhY2NvdW50X2lkIjoxMjM0NTY3ODkwfQ"
  }
}
```

- `errors` (`tags-list-key-summary.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`tags-list-key-summary.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`tags-list-key-summary.response.200.errors.message`; string, required)
  - `documentation_url` (`tags-list-key-summary.response.200.errors.documentation_url`; string, optional)
  - `source` (`tags-list-key-summary.response.200.errors.source`; object, optional)
    - `pointer` (`tags-list-key-summary.response.200.errors.source.pointer`; string, optional)
- `messages` (`tags-list-key-summary.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`tags-list-key-summary.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`tags-list-key-summary.response.200.messages.message`; string, required)
  - `documentation_url` (`tags-list-key-summary.response.200.messages.documentation_url`; string, optional)
  - `source` (`tags-list-key-summary.response.200.messages.source`; object, optional)
    - `pointer` (`tags-list-key-summary.response.200.messages.source.pointer`; string, optional)
- `success` (`tags-list-key-summary.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`tags-list-key-summary.response.200.result`; array of object, optional) — Contains an array of tag keys with their distinct values.
  - example: `[{"key":"environment","values":["production","staging"]},{"key":"team","values":["engineering","platform"]}]`
  - `key` (`tags-list-key-summary.response.200.result.key`; string, required) — A tag key.
    - example: `"environment"`
  - `values` (`tags-list-key-summary.response.200.result.values`; array of string, required) — All distinct values for this tag key.
    - example: `["production","staging"]`
- `result_info` (`tags-list-key-summary.response.200.result_info`; object, optional)
  - `count` (`tags-list-key-summary.response.200.result_info.count`; integer, optional) — Indicates the number of results returned in the current page.
    - example: `20`
  - `cursor` (`tags-list-key-summary.response.200.result_info.cursor`; string, optional, nullable) — Provides a cursor for the next page of results. Include this value in the next request to continue pagination.
    - example: `"eyJhY2NvdW50X2lkIjoxMjM0NTY3ODkwfQ"`

### 4XX

List tag key summary response failure.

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

- `errors` (`tags-list-key-summary.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tags-list-key-summary.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tags-list-key-summary.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tags-list-key-summary.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

List tag key summary response failure.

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

- `errors` (`tags-list-key-summary.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tags-list-key-summary.response.5XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tags-list-key-summary.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tags-list-key-summary.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/tagging/summary/methods/get/index.md
