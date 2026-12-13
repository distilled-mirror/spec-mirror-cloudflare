---
title: "Organization Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Organization Details

> **Deprecated.**

Path: API Reference › User › Organizations

`GET /user/organizations/{organization_id}`

URL: `https://api.cloudflare.com/client/v4/user/organizations/{organization_id}`

Gets a specific organization the user is associated with.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `organization_id` (`user'-s-organizations-organization-details.path.organization_id`; string, required) — Identifier
  - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/organizations/$ORGANIZATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const organization = await client.user.organizations.get('023e105f4ecef8ad9ca31a8372d0c353');

console.log(organization);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
organization = client.user.organizations.get(
    "023e105f4ecef8ad9ca31a8372d0c353",
)
print(organization)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  organization, err := client.User.Organizations.Get(context.TODO(), "023e105f4ecef8ad9ca31a8372d0c353")
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", organization)
}

```

## Responses

### 200

Organization Details response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`user'-s-organizations-organization-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user'-s-organizations-organization-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user'-s-organizations-organization-details.response.200.errors.message`; string, required)
  - `documentation_url` (`user'-s-organizations-organization-details.response.200.errors.documentation_url`; string, optional)
  - `source` (`user'-s-organizations-organization-details.response.200.errors.source`; object, optional)
    - `pointer` (`user'-s-organizations-organization-details.response.200.errors.source.pointer`; string, optional)
- `messages` (`user'-s-organizations-organization-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user'-s-organizations-organization-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user'-s-organizations-organization-details.response.200.messages.message`; string, required)
  - `documentation_url` (`user'-s-organizations-organization-details.response.200.messages.documentation_url`; string, optional)
  - `source` (`user'-s-organizations-organization-details.response.200.messages.source`; object, optional)
    - `pointer` (`user'-s-organizations-organization-details.response.200.messages.source.pointer`; string, optional)
- `success` (`user'-s-organizations-organization-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`user'-s-organizations-organization-details.response.200.result`; object, optional)

### 4XX

Organization Details response failure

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

- `errors` (`user'-s-organizations-organization-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user'-s-organizations-organization-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user'-s-organizations-organization-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user'-s-organizations-organization-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/organizations/methods/get/index.md
