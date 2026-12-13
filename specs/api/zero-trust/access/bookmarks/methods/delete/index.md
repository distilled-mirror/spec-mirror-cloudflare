---
title: "Delete a Bookmark application"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a Bookmark application

> **Deprecated.**

Path: API Reference › Zero Trust › Access › Bookmarks

`DELETE /accounts/{account_id}/access/bookmarks/{bookmark_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/bookmarks/{bookmark_id}`

Deletes a Bookmark application.

Accepted token permissions (at least one required): `Access: Apps Write`, `Zero Trust Write`, `Access: Apps and Policies Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `bookmark_id` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.path.bookmark_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/bookmarks/$BOOKMARK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const bookmark = await client.zeroTrust.access.bookmarks.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '699d98642c564d2e855e9661899b7252' },
);

console.log(bookmark.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bookmark = client.zero_trust.access.bookmarks.delete(
    bookmark_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(bookmark.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  bookmark, err := client.ZeroTrust.Access.Bookmarks.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessBookmarkDeleteParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", bookmark.ID)
}

```

## Responses

### 200

Delete a Bookmark application response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

- `errors` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.errors.message`; string, required)
  - `documentation_url` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.errors.source`; object, optional)
    - `pointer` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.messages.message`; string, required)
  - `documentation_url` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.messages.source`; object, optional)
    - `pointer` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.messages.source.pointer`; string, optional)
- `success` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.result`; object, optional)
  - `id` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.200.result.id`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

### 4XX

Delete a Bookmark application response failure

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

- `errors` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-bookmark-applications-(-deprecated)-delete-a-bookmark-application.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/bookmarks/methods/delete/index.md
