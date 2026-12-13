---
title: "Deletes security.txt"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Deletes security.txt

Path: API Reference › Security TXT

`DELETE /zones/{zone_id}/security-center/securitytxt`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/security-center/securitytxt`

Removes the security.txt file configuration for a zone. The /.well-known/security.txt endpoint will no longer be served.

Accepted token permissions (at least one required): `Zone Settings Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`delete-security-txt.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf security-txt delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/security-center/securitytxt \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const securityTXT = await client.securityTXT.delete({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(securityTXT.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
security_txt = client.security_txt.delete(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(security_txt.errors)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/security_txt"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  securityTXT, err := client.SecurityTXT.Delete(context.TODO(), security_txt.SecurityTXTDeleteParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", securityTXT.Errors)
}

```

## Responses

### 200

The request was successful.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`delete-security-txt.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`delete-security-txt.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-security-txt.response.200.errors.message`; string, required)
  - `documentation_url` (`delete-security-txt.response.200.errors.documentation_url`; string, optional)
  - `source` (`delete-security-txt.response.200.errors.source`; object, optional)
    - `pointer` (`delete-security-txt.response.200.errors.source.pointer`; string, optional)
- `messages` (`delete-security-txt.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`delete-security-txt.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-security-txt.response.200.messages.message`; string, required)
  - `documentation_url` (`delete-security-txt.response.200.messages.documentation_url`; string, optional)
  - `source` (`delete-security-txt.response.200.messages.source`; object, optional)
    - `pointer` (`delete-security-txt.response.200.messages.source.pointer`; string, optional)
- `success` (`delete-security-txt.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

A client error occurred.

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

- `errors` (`delete-security-txt.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`delete-security-txt.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`delete-security-txt.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`delete-security-txt.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-txt/methods/delete/index.md
