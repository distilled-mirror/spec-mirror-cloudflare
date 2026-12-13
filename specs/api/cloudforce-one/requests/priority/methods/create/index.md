---
title: "Create a New Priority Intelligence Requirement"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a New Priority Intelligence Requirement

Path: API Reference › Cloudforce One › Requests › Priority

`POST /accounts/{account_id}/cloudforce-one/requests/priority/new`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/requests/priority/new`

Creates a new priority intelligence request in Cloudforce One.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-priority-new.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `labels` (`cloudforce-one-priority-new.labels`; array of string, required) — List of labels.
  - example: `["DoS","CVE"]`
- `priority` (`cloudforce-one-priority-new.priority`; integer, required) — Priority.
  - example: `1`
- `requirement` (`cloudforce-one-priority-new.requirement`; string, required) — Requirement.
  - example: `"DoS attacks carried out by CVEs"`
- `tlp` (`cloudforce-one-priority-new.tlp`; string, required) — The CISA defined Traffic Light Protocol (TLP).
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
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/requests/priority/new \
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

const priority = await client.cloudforceOne.requests.priority.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  labels: ['DoS', 'CVE'],
  priority: 1,
  requirement: 'DoS attacks carried out by CVEs',
  tlp: 'clear',
});

console.log(priority.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
priority = client.cloudforce_one.requests.priority.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    labels=["DoS", "CVE"],
    priority=1,
    requirement="DoS attacks carried out by CVEs",
    tlp="clear",
)
print(priority.id)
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
  priority, err := client.CloudforceOne.Requests.Priority.New(context.TODO(), cloudforce_one.RequestPriorityNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    PriorityEdit: cloudforce_one.PriorityEditParam{
      Labels: cloudflare.F([]cloudforce_one.LabelParam{"DoS", "CVE"}),
      Priority: cloudflare.F(int64(1)),
      Requirement: cloudflare.F("DoS attacks carried out by CVEs"),
      TLP: cloudflare.F(cloudforce_one.PriorityEditTLPClear),
    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", priority.ID)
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

Create priority response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created": "2022-04-01T05:20:00Z",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "labels": [
      "DoS",
      "CVE"
    ],
    "priority": 1,
    "requirement": "DoS attacks carried out by CVEs",
    "tlp": "clear",
    "updated": "2022-04-01T05:20:00Z"
  }
}
```

- `errors` (`cloudforce-one-priority-new.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-priority-new.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-priority-new.response.200.errors.message`; string, required)
  - `documentation_url` (`cloudforce-one-priority-new.response.200.errors.documentation_url`; string, optional)
  - `source` (`cloudforce-one-priority-new.response.200.errors.source`; object, optional)
    - `pointer` (`cloudforce-one-priority-new.response.200.errors.source.pointer`; string, optional)
- `messages` (`cloudforce-one-priority-new.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-priority-new.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-priority-new.response.200.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-priority-new.response.200.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-priority-new.response.200.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-priority-new.response.200.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-priority-new.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`cloudforce-one-priority-new.response.200.result`; object, optional)
  - `created` (`cloudforce-one-priority-new.response.200.result.created`; string, required) — Priority creation time.
    - format: `date-time` · example: `"2022-04-01T05:20:00Z"`
  - `id` (`cloudforce-one-priority-new.response.200.result.id`; string, required) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `labels` (`cloudforce-one-priority-new.response.200.result.labels`; array of string, required) — List of labels.
    - example: `["DoS","CVE"]`
  - `priority` (`cloudforce-one-priority-new.response.200.result.priority`; integer, required) — Priority.
    - example: `1`
  - `requirement` (`cloudforce-one-priority-new.response.200.result.requirement`; string, required) — Requirement.
    - example: `"DoS attacks carried out by CVEs"`
  - `tlp` (`cloudforce-one-priority-new.response.200.result.tlp`; string, required) — The CISA defined Traffic Light Protocol (TLP).
    - one of `"clear"`, `"amber"`, `"amber-strict"`, `"green"`, `"red"`
  - `updated` (`cloudforce-one-priority-new.response.200.result.updated`; string, required) — Priority last updated time.
    - format: `date-time` · example: `"2022-04-01T05:20:00Z"`

### 4XX

Create priority response  failure.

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

- `errors` (`cloudforce-one-priority-new.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`cloudforce-one-priority-new.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-priority-new.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-priority-new.response.4XX.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-priority-new.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-priority-new.response.4XX.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-priority-new.response.4XX.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-priority-new.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/priority/methods/create/index.md
