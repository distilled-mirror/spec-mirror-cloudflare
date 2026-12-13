---
title: "Delete a zone snippet"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a zone snippet

Path: API Reference › Snippets

`DELETE /zones/{zone_id}/snippets/{snippet_name}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/snippets/{snippet_name}`

Deletes a snippet belonging to the zone. Returns a 4XX response if the zone or snippet no longer exists.

Accepted token permissions (at least one required): `Snippets Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`deleteZoneSnippet.path.zone_id`; string, required) — Use this field to specify the unique ID of the zone.
  - pattern: `^[0-9a-f]{32}$` · example: `"9f1839b6152d298aca64c4e906b6d074"`
- `snippet_name` (`deleteZoneSnippet.path.snippet_name`; string, required) — Identify the snippet.
  - pattern: `^[A-Za-z0-9_]+$` · example: `"my_snippet"`

## Code samples

### cf CLI

```cf
cf snippets delete <snippet-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/snippets/$SNIPPET_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const snippet = await client.snippets.delete('my_snippet', {
  zone_id: '9f1839b6152d298aca64c4e906b6d074',
});

console.log(snippet);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
snippet = client.snippets.delete(
    snippet_name="my_snippet",
    zone_id="9f1839b6152d298aca64c4e906b6d074",
)
print(snippet)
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
  snippet, err := client.Snippets.Delete(
    context.TODO(),
    "my_snippet",
    snippets.SnippetDeleteParams{
      ZoneID: cloudflare.F("9f1839b6152d298aca64c4e906b6d074"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", snippet)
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

Return a null response.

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
  "result": null
}
```

- `errors` (`deleteZoneSnippet.response.200.errors`; array of object, required)
  - one of `[]`
- `messages` (`deleteZoneSnippet.response.200.messages`; array of object, required) — Contain warning messages.
  - `message` (`deleteZoneSnippet.response.200.messages.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteZoneSnippet.response.200.messages.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `success` (`deleteZoneSnippet.response.200.success`; boolean, required)
  - one of `true`
- `result` (`deleteZoneSnippet.response.200.result`; object, required, nullable)
  - one of `null`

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

- `errors` (`deleteZoneSnippet.response.4XX.errors`; array of object, required) — Lists error messages.
  - `message` (`deleteZoneSnippet.response.4XX.errors.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteZoneSnippet.response.4XX.errors.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `messages` (`deleteZoneSnippet.response.4XX.messages`; array of object, required) — Contain warning messages.
  - `message` (`deleteZoneSnippet.response.4XX.messages.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteZoneSnippet.response.4XX.messages.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `success` (`deleteZoneSnippet.response.4XX.success`; boolean, required)
  - one of `false`
- `result` (`deleteZoneSnippet.response.4XX.result`; object, required, nullable)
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

- `errors` (`deleteZoneSnippet.response.5XX.errors`; array of object, required) — Lists error messages.
  - `message` (`deleteZoneSnippet.response.5XX.errors.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteZoneSnippet.response.5XX.errors.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `messages` (`deleteZoneSnippet.response.5XX.messages`; array of object, required) — Contain warning messages.
  - `message` (`deleteZoneSnippet.response.5XX.messages.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteZoneSnippet.response.5XX.messages.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `success` (`deleteZoneSnippet.response.5XX.success`; boolean, required)
  - one of `false`
- `result` (`deleteZoneSnippet.response.5XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/snippets/methods/delete/index.md
