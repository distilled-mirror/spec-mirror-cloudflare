---
title: "Get Priority Intelligence Requirement Quota"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Priority Intelligence Requirement Quota

Path: API Reference › Cloudforce One › Requests › Priority

`GET /accounts/{account_id}/cloudforce-one/requests/priority/quota`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/requests/priority/quota`

Retrieves quota usage for Cloudforce One priority requests.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-priority-quota.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/requests/priority/quota \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const quota = await client.cloudforceOne.requests.priority.quota({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(quota.anniversary_date);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
quota = client.cloudforce_one.requests.priority.quota(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(quota.anniversary_date)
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
  quota, err := client.CloudforceOne.Requests.Priority.Quota(context.TODO(), cloudforce_one.RequestPriorityQuotaParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", quota.AnniversaryDate)
}

```

## Responses

### 200

Get priority quota response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "anniversary_date": "2022-04-01T00:00:00Z",
    "quarter_anniversary_date": "2022-04-01T00:00:00Z",
    "quota": 120,
    "remaining": 64
  }
}
```

- `errors` (`cloudforce-one-priority-quota.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-priority-quota.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-priority-quota.response.200.errors.message`; string, required)
  - `documentation_url` (`cloudforce-one-priority-quota.response.200.errors.documentation_url`; string, optional)
  - `source` (`cloudforce-one-priority-quota.response.200.errors.source`; object, optional)
    - `pointer` (`cloudforce-one-priority-quota.response.200.errors.source.pointer`; string, optional)
- `messages` (`cloudforce-one-priority-quota.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-priority-quota.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-priority-quota.response.200.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-priority-quota.response.200.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-priority-quota.response.200.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-priority-quota.response.200.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-priority-quota.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`cloudforce-one-priority-quota.response.200.result`; object, optional)
  - `anniversary_date` (`cloudforce-one-priority-quota.response.200.result.anniversary_date`; string, optional) — Anniversary date is when annual quota limit is refreshed.
    - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
  - `quarter_anniversary_date` (`cloudforce-one-priority-quota.response.200.result.quarter_anniversary_date`; string, optional) — Quarter anniversary date is when quota limit is refreshed each quarter.
    - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
  - `quota` (`cloudforce-one-priority-quota.response.200.result.quota`; integer, optional) — Tokens for the quarter.
    - example: `120`
  - `remaining` (`cloudforce-one-priority-quota.response.200.result.remaining`; integer, optional) — Tokens remaining for the quarter.
    - example: `64`

### 4XX

Get priority quota response failure.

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

- `errors` (`cloudforce-one-priority-quota.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`cloudforce-one-priority-quota.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-priority-quota.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-priority-quota.response.4XX.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-priority-quota.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-priority-quota.response.4XX.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-priority-quota.response.4XX.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-priority-quota.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/priority/methods/quota/index.md
