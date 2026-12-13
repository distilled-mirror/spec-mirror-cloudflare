---
title: "Update a Priority Intelligence Requirement"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a Priority Intelligence Requirement

Path: API Reference › Cloudforce One › Requests › Priority

`PUT /accounts/{account_id}/cloudforce-one/requests/priority/{priority_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/requests/priority/{priority_id}`

Updates a priority intelligence request in Cloudforce One.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-priority-update.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `priority_id` (`cloudforce-one-priority-update.path.priority_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `labels` (`cloudforce-one-priority-update.labels`; array of string, required) — List of labels.
  - example: `["DoS","CVE"]`
- `priority` (`cloudforce-one-priority-update.priority`; integer, required) — Priority.
  - example: `1`
- `requirement` (`cloudforce-one-priority-update.requirement`; string, required) — Requirement.
  - example: `"DoS attacks carried out by CVEs"`
- `tlp` (`cloudforce-one-priority-update.tlp`; string, required) — The CISA defined Traffic Light Protocol (TLP).
  - one of `"clear"`, `"amber"`, `"amber-strict"`, `"green"`, `"red"`

## Example request

```json
{
  "labels": [
    "DoS",
    "CVE"
  ],
  "priority": 1,
  "requirement": "DoS attacks carried out by CVEs",
  "tlp": "clear"
}
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/requests/priority/$PRIORITY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"labels":["DoS","CVE"],"priority":1,"requirement":"DoS attacks carried out by CVEs","tlp":"clear"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const item = await client.cloudforceOne.requests.priority.update(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    labels: ['DoS', 'CVE'],
    priority: 1,
    requirement: 'DoS attacks carried out by CVEs',
    tlp: 'clear',
  },
);

console.log(item.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
item = client.cloudforce_one.requests.priority.update(
    priority_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    labels=["DoS", "CVE"],
    priority=1,
    requirement="DoS attacks carried out by CVEs",
    tlp="clear",
)
print(item.id)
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
  item, err := client.CloudforceOne.Requests.Priority.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    cloudforce_one.RequestPriorityUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      PriorityEdit: cloudforce_one.PriorityEditParam{
        Labels: cloudflare.F([]cloudforce_one.LabelParam{"DoS", "CVE"}),
        Priority: cloudflare.F(int64(1)),
        Requirement: cloudflare.F("DoS attacks carried out by CVEs"),
        TLP: cloudflare.F(cloudforce_one.PriorityEditTLPClear),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", item.ID)
}

```

### Terraform

```terraform
resource "cloudflare_cloudforce_one_request_priority" "example_cloudforce_one_request_priority" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  labels = ["DoS", "CVE"]
  priority = 1
  requirement = "DoS attacks carried out by CVEs"
  tlp = "clear"
}

# Import an existing cloudflare_cloudforce_one_request_priority:
# terraform import cloudflare_cloudforce_one_request_priority.example '<account_id>/<priority_id>'
```

## Responses

### 200

Update priority response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "completed": "2022-04-01T05:20:00Z",
    "content": "What regions were most effected by the recent DoS?",
    "created": "2022-04-01T05:20:00Z",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "message_tokens": 1,
    "priority": "2022-04-01T05:20:00Z",
    "readable_id": "RFI-2022-000001",
    "request": "Victomology",
    "status": "open",
    "summary": "DoS attack",
    "tlp": "clear",
    "tokens": 16,
    "updated": "2022-04-01T05:20:00Z"
  }
}
```

- `errors` (`cloudforce-one-priority-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-priority-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-priority-update.response.200.errors.message`; string, required)
  - `documentation_url` (`cloudforce-one-priority-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`cloudforce-one-priority-update.response.200.errors.source`; object, optional)
    - `pointer` (`cloudforce-one-priority-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`cloudforce-one-priority-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-priority-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-priority-update.response.200.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-priority-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-priority-update.response.200.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-priority-update.response.200.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-priority-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`cloudforce-one-priority-update.response.200.result`; object, optional)
  - `content` (`cloudforce-one-priority-update.response.200.result.content`; string, required) — Request content.
    - example: `"What regions were most effected by the recent DoS?"`
  - `created` (`cloudforce-one-priority-update.response.200.result.created`; string, required)
    - format: `date-time` · example: `"2022-04-01T05:20:00Z"`
  - `id` (`cloudforce-one-priority-update.response.200.result.id`; string, required) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `priority` (`cloudforce-one-priority-update.response.200.result.priority`; string, required)
    - format: `date-time` · example: `"2022-04-01T05:20:00Z"`
  - `request` (`cloudforce-one-priority-update.response.200.result.request`; string, required) — Requested information from request.
    - example: `"Victomology"`
  - `summary` (`cloudforce-one-priority-update.response.200.result.summary`; string, required) — Brief description of the request.
    - example: `"DoS attack"`
  - `tlp` (`cloudforce-one-priority-update.response.200.result.tlp`; string, required) — The CISA defined Traffic Light Protocol (TLP).
    - one of `"clear"`, `"amber"`, `"amber-strict"`, `"green"`, `"red"`
  - `updated` (`cloudforce-one-priority-update.response.200.result.updated`; string, required)
    - format: `date-time` · example: `"2022-04-01T05:20:00Z"`
  - `completed` (`cloudforce-one-priority-update.response.200.result.completed`; string, optional)
    - format: `date-time` · example: `"2022-04-01T05:20:00Z"`
  - `message_tokens` (`cloudforce-one-priority-update.response.200.result.message_tokens`; integer, optional) — Tokens for the request messages.
    - example: `1`
  - `readable_id` (`cloudforce-one-priority-update.response.200.result.readable_id`; string, optional) — Readable Request ID.
    - example: `"RFI-2022-000001"`
  - `status` (`cloudforce-one-priority-update.response.200.result.status`; string, optional) — Request Status.
    - one of `"open"`, `"accepted"`, `"reported"`, `"approved"`, `"completed"`, `"declined"`
  - `tokens` (`cloudforce-one-priority-update.response.200.result.tokens`; integer, optional) — Tokens for the request.
    - example: `16`

### 4XX

Update priority response failure.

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

- `errors` (`cloudforce-one-priority-update.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`cloudforce-one-priority-update.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-priority-update.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-priority-update.response.4XX.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-priority-update.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-priority-update.response.4XX.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-priority-update.response.4XX.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-priority-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/priority/methods/update/index.md
