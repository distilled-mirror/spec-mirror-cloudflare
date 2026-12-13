---
title: "Delete a tag"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a tag

Path: API Reference › Cloudforce One › Threat Intel › Tags

`DELETE /accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}`

Deletes a tag by its UUID.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_TagDelete.path.account_id`; string, required) — Account ID.
- `tag_uuid` (`delete_TagDelete.path.tag_uuid`; string, required) — Tag UUID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags delete <tag-uuid>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tags/$TAG_UUID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tag = await client.cloudforceOne.threatEvents.tags.delete('tag_uuid', {
  account_id: 'account_id',
});

console.log(tag.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tag = client.cloudforce_one.threat_events.tags.delete(
    tag_uuid="tag_uuid",
    account_id="account_id",
)
print(tag.uuid)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  tag, err := client.CloudforceOne.ThreatEvents.Tags.Delete(
    context.TODO(),
    "tag_uuid",
    cloudforce_one.ThreatEventTagDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tag.UUID)
}

```

## Responses

### 200

Returns the uuid of the deleted tag.

#### Example

```json
{
  "uuid": "12345678-1234-1234-1234-1234567890ab"
}
```

- `uuid` (`delete_TagDelete.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`delete_TagDelete.response.400.errors`; array of object, required)
  - `message` (`delete_TagDelete.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_TagDelete.response.400.result`; object, required)
- `success` (`delete_TagDelete.response.400.success`; boolean, required)

### 404

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`delete_TagDelete.response.404.errors`; array of object, required)
  - `message` (`delete_TagDelete.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_TagDelete.response.404.result`; object, required)
- `success` (`delete_TagDelete.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/methods/delete/index.md
