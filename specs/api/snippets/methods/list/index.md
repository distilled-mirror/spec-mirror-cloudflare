---
title: "List zone snippets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List zone snippets

Path: API Reference › Snippets

`GET /zones/{zone_id}/snippets`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/snippets`

Fetches all snippets belonging to the zone.

Accepted token permissions (at least one required): `Snippets Write`, `Snippets Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`listZoneSnippets.path.zone_id`; string, required) — Use this field to specify the unique ID of the zone.
  - pattern: `^[0-9a-f]{32}$` · example: `"9f1839b6152d298aca64c4e906b6d074"`

## Query parameters

- `page` (`listZoneSnippets.query.page`; integer, optional) — Specifies the current page number.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`listZoneSnippets.query.per_page`; integer, optional) — Specifies how many results to return per page.
  - minimum: `1` · default: `25` · example: `25`

## Code samples

### cf CLI

```cf
cf snippets list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/snippets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const snippetListResponse of client.snippets.list({
  zone_id: '9f1839b6152d298aca64c4e906b6d074',
})) {
  console.log(snippetListResponse.created_on);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.snippets.list(
    zone_id="9f1839b6152d298aca64c4e906b6d074",
)
page = page.result[0]
print(page.created_on)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/snippets"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Snippets.List(context.TODO(), snippets.SnippetListParams{
    ZoneID: cloudflare.F("9f1839b6152d298aca64c4e906b6d074"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
# No HCL example is available for cloudflare_snippet_list.

# No HCL example is available for cloudflare_snippets_list.
```

## Responses

### 200

A snippets response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "something bad happened"
    }
  ],
  "messages": [
    {
      "code": 10000,
      "message": "something bad happened"
    }
  ],
  "success": true,
  "result": [
    {
      "created_on": "2000-01-01T00:00:00.000000Z",
      "modified_on": "2000-01-01T00:00:00.000000Z",
      "snippet_name": "my_snippet"
    }
  ],
  "result_info": {
    "count": 25,
    "page": 1,
    "per_page": 25,
    "total_count": 100,
    "total_pages": 10
  }
}
```

- `errors` (`listZoneSnippets.response.200.errors`; array of object, required)
  - one of `[]`
- `messages` (`listZoneSnippets.response.200.messages`; array of object, required) — Contain warning messages.
  - `message` (`listZoneSnippets.response.200.messages.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listZoneSnippets.response.200.messages.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `success` (`listZoneSnippets.response.200.success`; boolean, required)
  - one of `true`
- `result` (`listZoneSnippets.response.200.result`; array of object, required) — Contain snippets.
  - `created_on` (`listZoneSnippets.response.200.result.created_on`; string, required) — Indicates when the snippet was created.
    - format: `date-time` · example: `"2000-01-01T00:00:00.000000Z"`
  - `snippet_name` (`listZoneSnippets.response.200.result.snippet_name`; string, required) — Identify the snippet.
    - pattern: `^[A-Za-z0-9_]+$` · example: `"my_snippet"`
  - `modified_on` (`listZoneSnippets.response.200.result.modified_on`; string, optional) — Indicates when the snippet was last modified.
    - format: `date-time` · example: `"2000-01-01T00:00:00.000000Z"`
- `result_info` (`listZoneSnippets.response.200.result_info`; object, optional) — Additional information to navigate the results.
  - `count` (`listZoneSnippets.response.200.result_info.count`; integer, required) — Specify the number of results in the current page.
    - minimum: `0` · example: `25`
  - `page` (`listZoneSnippets.response.200.result_info.page`; integer, required) — Specifies the current page number.
    - minimum: `1` · default: `1` · example: `1`
  - `per_page` (`listZoneSnippets.response.200.result_info.per_page`; integer, required) — Specifies how many results to return per page.
    - minimum: `1` · default: `25` · example: `25`
  - `total_count` (`listZoneSnippets.response.200.result_info.total_count`; integer, required) — Specify the total number of results.
    - minimum: `0` · example: `100`
  - `total_pages` (`listZoneSnippets.response.200.result_info.total_pages`; integer, required) — Specify the total number of pages.
    - minimum: `1` · example: `10`

### 4XX

Return a failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "something bad happened"
    }
  ],
  "messages": [
    {
      "code": 10000,
      "message": "something bad happened"
    }
  ],
  "success": false,
  "result": null
}
```

- `errors` (`listZoneSnippets.response.4XX.errors`; array of object, required) — Lists error messages.
  - `message` (`listZoneSnippets.response.4XX.errors.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listZoneSnippets.response.4XX.errors.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `messages` (`listZoneSnippets.response.4XX.messages`; array of object, required) — Contain warning messages.
  - `message` (`listZoneSnippets.response.4XX.messages.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listZoneSnippets.response.4XX.messages.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `success` (`listZoneSnippets.response.4XX.success`; boolean, required)
  - one of `false`
- `result` (`listZoneSnippets.response.4XX.result`; object, required, nullable)
  - one of `null`

### 5XX

Return a failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "something bad happened"
    }
  ],
  "messages": [
    {
      "code": 10000,
      "message": "something bad happened"
    }
  ],
  "success": false,
  "result": null
}
```

- `errors` (`listZoneSnippets.response.5XX.errors`; array of object, required) — Lists error messages.
  - `message` (`listZoneSnippets.response.5XX.errors.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listZoneSnippets.response.5XX.errors.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `messages` (`listZoneSnippets.response.5XX.messages`; array of object, required) — Contain warning messages.
  - `message` (`listZoneSnippets.response.5XX.messages.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listZoneSnippets.response.5XX.messages.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `success` (`listZoneSnippets.response.5XX.success`; boolean, required)
  - one of `false`
- `result` (`listZoneSnippets.response.5XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/snippets/methods/list/index.md
