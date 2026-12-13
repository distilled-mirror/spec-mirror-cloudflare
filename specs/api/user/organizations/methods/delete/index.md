---
title: "Leave Organization"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Leave Organization

> **Deprecated.**

Path: API Reference › User › Organizations

`DELETE /user/organizations/{organization_id}`

URL: `https://api.cloudflare.com/client/v4/user/organizations/{organization_id}`

Removes association to an organization.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `organization_id` (`user'-s-organizations-leave-organization.path.organization_id`; string, required) — Identifier
  - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/user/organizations/$ORGANIZATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const organization = await client.user.organizations.delete('023e105f4ecef8ad9ca31a8372d0c353');

console.log(organization.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
organization = client.user.organizations.delete(
    "023e105f4ecef8ad9ca31a8372d0c353",
)
print(organization.id)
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
  organization, err := client.User.Organizations.Delete(context.TODO(), "023e105f4ecef8ad9ca31a8372d0c353")
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", organization.ID)
}

```

## Responses

### 200

Leave Organization response

#### Example

```json
{
  "id": "023e105f4ecef8ad9ca31a8372d0c353"
}
```

- `id` (`user'-s-organizations-leave-organization.response.200.id`; string, optional) — Identifier
  - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Leave Organization response failure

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

- `errors` (`user'-s-organizations-leave-organization.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user'-s-organizations-leave-organization.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user'-s-organizations-leave-organization.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user'-s-organizations-leave-organization.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/organizations/methods/delete/index.md
