---
title: "Get a zone snippet content"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a zone snippet content

Path: API Reference › Snippets › Content

`GET /zones/{zone_id}/snippets/{snippet_name}/content`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/snippets/{snippet_name}/content`

Fetches the content of a snippet belonging to the zone.

Accepted token permissions (at least one required): `Snippets Write`, `Snippets Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`getZoneSnippetContent.path.zone_id`; string, required) — Use this field to specify the unique ID of the zone.
  - pattern: `^[0-9a-f]{32}$` · example: `"9f1839b6152d298aca64c4e906b6d074"`
- `snippet_name` (`getZoneSnippetContent.path.snippet_name`; string, required) — Identify the snippet.
  - pattern: `^[A-Za-z0-9_]+$` · example: `"my_snippet"`

## Code samples

### cf CLI

```cf
cf snippets content get <snippet-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/snippets/$SNIPPET_NAME/content \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const content = await client.snippets.content.get('my_snippet', {
  zone_id: '9f1839b6152d298aca64c4e906b6d074',
});

console.log(content);

const data = await content.blob();
console.log(data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
content = client.snippets.content.get(
    snippet_name="my_snippet",
    zone_id="9f1839b6152d298aca64c4e906b6d074",
)
print(content)
data = content.read()
print(data)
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
  content, err := client.Snippets.Content.Get(
    context.TODO(),
    "my_snippet",
    snippets.ContentGetParams{
      ZoneID: cloudflare.F("9f1839b6152d298aca64c4e906b6d074"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", content)
}

```

### Terraform

```terraform
resource "cloudflare_snippet" "example_snippet" {
  zone_id      = "9f1839b6152d298aca64c4e906b6d074"
  snippet_name = "my_snippet"
  files = [
    {
      name    = "main.js"
      content = <<-EOT
      export default {
        async fetch(request) {
          return new Response('Hello, World!');
        }
      }
      EOT
    }
  ]
  metadata = {
    main_module = "main.js"
  }
}

# Import an existing cloudflare_snippet:
# terraform import cloudflare_snippet.example '<zone_id>/<snippet_name>'
```

## Responses

### 200

Return snippet content.

#### Example

```text
{
  "property1": [
    "string"
  ],
  "property2": [
    "string"
  ]
}
```

Headers:

- `cf-entrypoint` (`getZoneSnippetContent.response.200.header.cf-entrypoint`; string, optional) — Specify the name of the file that contains the main module of the snippet.
  - minLength: `1` · example: `"main.js"`

#### Body (multipart/form-data)

Type: `map<array<string>>`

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

- `errors` (`getZoneSnippetContent.response.4XX.errors`; array of object, required) — Lists error messages.
  - `message` (`getZoneSnippetContent.response.4XX.errors.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`getZoneSnippetContent.response.4XX.errors.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `messages` (`getZoneSnippetContent.response.4XX.messages`; array of object, required) — Contain warning messages.
  - `message` (`getZoneSnippetContent.response.4XX.messages.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`getZoneSnippetContent.response.4XX.messages.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `success` (`getZoneSnippetContent.response.4XX.success`; boolean, required)
  - one of `false`
- `result` (`getZoneSnippetContent.response.4XX.result`; object, required, nullable)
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

- `errors` (`getZoneSnippetContent.response.5XX.errors`; array of object, required) — Lists error messages.
  - `message` (`getZoneSnippetContent.response.5XX.errors.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`getZoneSnippetContent.response.5XX.errors.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `messages` (`getZoneSnippetContent.response.5XX.messages`; array of object, required) — Contain warning messages.
  - `message` (`getZoneSnippetContent.response.5XX.messages.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`getZoneSnippetContent.response.5XX.messages.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `success` (`getZoneSnippetContent.response.5XX.success`; boolean, required)
  - one of `false`
- `result` (`getZoneSnippetContent.response.5XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/snippets/content/methods/get/index.md
