---
title: "Update a zone snippet"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a zone snippet

Path: API Reference › Snippets

`PUT /zones/{zone_id}/snippets/{snippet_name}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/snippets/{snippet_name}`

Creates or updates a snippet belonging to the zone.

Accepted token permissions (at least one required): `Snippets Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`updateZoneSnippet.path.zone_id`; string, required) — Use this field to specify the unique ID of the zone.
  - pattern: `^[0-9a-f]{32}$` · example: `"9f1839b6152d298aca64c4e906b6d074"`
- `snippet_name` (`updateZoneSnippet.path.snippet_name`; string, required) — Identify the snippet.
  - pattern: `^[A-Za-z0-9_]+$` · example: `"my_snippet"`

## Request body (multipart/form-data)

_Required._

- `metadata` (`updateZoneSnippet.metadata`; object, required) — Provide metadata about the snippet.
  - `main_module` (`updateZoneSnippet.metadata.main_module`; string, required) — Specify the name of the file that contains the main module of the snippet.
    - minLength: `1` · example: `"main.js"`

## Example request

```text
{
  "metadata": {
    "main_module": "main.js"
  },
  "property1": [
    "string"
  ],
  "property2": [
    "string"
  ]
}
```

## Code samples

### cf CLI

```cf
cf snippets update <snippet-name>
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const snippet = await client.snippets.update('my_snippet', {
  zone_id: '9f1839b6152d298aca64c4e906b6d074',
  metadata: { main_module: 'main.js' },
});

console.log(snippet.created_on);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
snippet = client.snippets.update(
    snippet_name="my_snippet",
    zone_id="9f1839b6152d298aca64c4e906b6d074",
    metadata={
        "main_module": "main.js"
    },
)
print(snippet.created_on)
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
  snippet, err := client.Snippets.Update(
    context.TODO(),
    "my_snippet",
    snippets.SnippetUpdateParams{
      ZoneID: cloudflare.F("9f1839b6152d298aca64c4e906b6d074"),
      Metadata: cloudflare.F(snippets.SnippetUpdateParamsMetadata{
        MainModule: cloudflare.F("main.js"),
      }),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", snippet.CreatedOn)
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

Return a snippet response.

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
  "result": {
    "created_on": "2000-01-01T00:00:00.000000Z",
    "modified_on": "2000-01-01T00:00:00.000000Z",
    "snippet_name": "my_snippet"
  }
}
```

- `errors` (`updateZoneSnippet.response.200.errors`; array of object, required)
  - one of `[]`
- `messages` (`updateZoneSnippet.response.200.messages`; array of object, required) — Contain warning messages.
  - `message` (`updateZoneSnippet.response.200.messages.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateZoneSnippet.response.200.messages.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `success` (`updateZoneSnippet.response.200.success`; boolean, required)
  - one of `true`
- `result` (`updateZoneSnippet.response.200.result`; object, required) — Define a snippet.
  - `created_on` (`updateZoneSnippet.response.200.result.created_on`; string, required) — Indicates when the snippet was created.
    - format: `date-time` · example: `"2000-01-01T00:00:00.000000Z"`
  - `snippet_name` (`updateZoneSnippet.response.200.result.snippet_name`; string, required) — Identify the snippet.
    - pattern: `^[A-Za-z0-9_]+$` · example: `"my_snippet"`
  - `modified_on` (`updateZoneSnippet.response.200.result.modified_on`; string, optional) — Indicates when the snippet was last modified.
    - format: `date-time` · example: `"2000-01-01T00:00:00.000000Z"`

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

- `errors` (`updateZoneSnippet.response.4XX.errors`; array of object, required) — Lists error messages.
  - `message` (`updateZoneSnippet.response.4XX.errors.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateZoneSnippet.response.4XX.errors.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `messages` (`updateZoneSnippet.response.4XX.messages`; array of object, required) — Contain warning messages.
  - `message` (`updateZoneSnippet.response.4XX.messages.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateZoneSnippet.response.4XX.messages.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `success` (`updateZoneSnippet.response.4XX.success`; boolean, required)
  - one of `false`
- `result` (`updateZoneSnippet.response.4XX.result`; object, required, nullable)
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

- `errors` (`updateZoneSnippet.response.5XX.errors`; array of object, required) — Lists error messages.
  - `message` (`updateZoneSnippet.response.5XX.errors.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateZoneSnippet.response.5XX.errors.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `messages` (`updateZoneSnippet.response.5XX.messages`; array of object, required) — Contain warning messages.
  - `message` (`updateZoneSnippet.response.5XX.messages.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateZoneSnippet.response.5XX.messages.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `success` (`updateZoneSnippet.response.5XX.success`; boolean, required)
  - one of `false`
- `result` (`updateZoneSnippet.response.5XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/snippets/methods/update/index.md
