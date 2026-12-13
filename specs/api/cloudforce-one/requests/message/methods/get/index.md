---
title: "List Request Messages"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Request Messages

Path: API Reference › Cloudforce One › Requests › Message

`POST /accounts/{account_id}/cloudforce-one/requests/{request_id}/message`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/requests/{request_id}/message`

Lists messages in a Cloudforce One intelligence request conversation.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-request-message-list.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `request_id` (`cloudforce-one-request-message-list.path.request_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `page` (`cloudforce-one-request-message-list.page`; integer, required) — Page number of results.
- `per_page` (`cloudforce-one-request-message-list.per_page`; integer, required) — Number of results per page.
  - example: `10`
- `after` (`cloudforce-one-request-message-list.after`; string, optional) — Retrieve mes ges created after this time.
  - format: `date-time` · example: `"2022-01-01T00:00:Z"`
- `before` (`cloudforce-one-request-message-list.before`; string, optional) — Retrieve messages created before this time.
  - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
- `sort_by` (`cloudforce-one-request-message-list.sort_by`; string, optional) — Field to sort results by.
  - example: `"created"`
- `sort_order` (`cloudforce-one-request-message-list.sort_order`; string, optional) — Sort order (asc or desc).
  - one of `"asc"`, `"desc"`

## Example request

```json
{
  "after": "2022-01-01T00:00:Z",
  "before": "2024-01-01T00:00:00Z",
  "page": 0,
  "per_page": 10,
  "sort_by": "created",
  "sort_order": "asc"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/requests/$REQUEST_ID/message \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"page":0,"per_page":10}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const message of client.cloudforceOne.requests.message.get(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    page: 0,
    per_page: 10,
  },
)) {
  console.log(message.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
page = client.cloudforce_one.requests.message.get(
    request_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    page=0,
    per_page=10,
)
page = page.result[0]
print(page.id)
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
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  page, err := client.CloudforceOne.Requests.Message.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    cloudforce_one.RequestMessageGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Page: cloudflare.F(int64(0)),
      PerPage: cloudflare.F(int64(10)),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
resource "cloudflare_cloudforce_one_request_message" "example_cloudforce_one_request_message" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  request_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  content = "Can you elaborate on the type of DoS that occurred?"
}

# Import an existing cloudflare_cloudforce_one_request_message:
# terraform import cloudflare_cloudforce_one_request_message.example '<account_id>/<request_id>/<page>/<per_page>'

data "cloudflare_cloudforce_one_request_message" "example_cloudforce_one_request_message" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  request_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  page = 0
  per_page = 10
  after = "2019-12-27T18:11:19.117Z"
  before = "2024-01-01T00:00:00Z"
  sort_by = "created"
  sort_order = "asc"
}
```

## Responses

### 200

List request messages response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "author": "user@domain.com",
      "content": "Can you elaborate on the type of DoS that occurred?",
      "created": "2022-01-01T00:00:00Z",
      "id": 0,
      "is_follow_on_request": true,
      "updated": "2022-01-01T00:00:00Z"
    }
  ]
}
```

- `errors` (`cloudforce-one-request-message-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-message-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-message-list.response.200.errors.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-message-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-message-list.response.200.errors.source`; object, optional)
    - `pointer` (`cloudforce-one-request-message-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`cloudforce-one-request-message-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-message-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-message-list.response.200.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-message-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-message-list.response.200.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-request-message-list.response.200.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-request-message-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`cloudforce-one-request-message-list.response.200.result`; array of object, optional)
  - `author` (`cloudforce-one-request-message-list.response.200.result.author`; string, required) — Author of message.
    - example: `"user@domain.com"`
  - `content` (`cloudforce-one-request-message-list.response.200.result.content`; string, required) — Content of message.
    - example: `"Can you elaborate on the type of DoS that occurred?"`
  - `id` (`cloudforce-one-request-message-list.response.200.result.id`; integer, required) — Message ID.
  - `is_follow_on_request` (`cloudforce-one-request-message-list.response.200.result.is_follow_on_request`; boolean, required) — Whether the message is a follow-on request.
  - `updated` (`cloudforce-one-request-message-list.response.200.result.updated`; string, required) — Defines the message last updated time.
    - format: `date-time` · example: `"2022-01-01T00:00:00Z"`
  - `created` (`cloudforce-one-request-message-list.response.200.result.created`; string, optional) — Defines the message creation time.
    - format: `date-time` · example: `"2022-01-01T00:00:00Z"`

### 4XX

List request messages response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 10433,
      "message": "request error"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`cloudforce-one-request-message-list.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`cloudforce-one-request-message-list.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-message-list.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-message-list.response.4XX.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-message-list.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-message-list.response.4XX.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-request-message-list.response.4XX.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-request-message-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/message/methods/get/index.md
