---
title: "Trigger Threat Signals feed poll"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Trigger Threat Signals feed poll

Path: API Reference › Cloudforce One › Threat Signals › Feeds

`POST /accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds/poll`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds/poll`

Starts an immediate poll of one or all Threat Signals feeds.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssFeedPoll.path.account_id`; string, required)

## Query parameters

- `feed_id` (`rssFeedPoll.query.feed_id`; any of, optional) — UUID of a specific feed to poll, or "all" to poll all feeds. Omit or pass "all" for all feeds.
  - any of the following:
    - `string`
    - `string`: one of `"all"`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals feeds poll
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/feeds/poll \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cloudforceOne.threatSignals.feeds.poll({ account_id: 'account_id' });

console.log(response.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cloudforce_one.threat_signals.feeds.poll(
    account_id="account_id",
)
print(response.errors)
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
  response, err := client.CloudforceOne.ThreatSignals.Feeds.Poll(context.TODO(), cloudforce_one.ThreatSignalFeedPollParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Errors)
}

```

## Responses

### 200

Threat Signals response.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {
    "errors": 0,
    "feeds": [
      {
        "feed_enabled": true,
        "feed_id": "9369c69c-ec8e-4e41-ac71-b17373635837",
        "status": "workflow_created",
        "workflow_id": "string"
      }
    ],
    "triggered": 0
  },
  "success": true
}
```

- `errors` (`rssFeedPoll.response.200.errors`; array of object, required)
  - `message` (`rssFeedPoll.response.200.errors.message`; string, required)
- `result` (`rssFeedPoll.response.200.result`; object, required)
  - `errors` (`rssFeedPoll.response.200.result.errors`; number, required)
  - `feeds` (`rssFeedPoll.response.200.result.feeds`; array of object, required)
    - `feed_id` (`rssFeedPoll.response.200.result.feeds.feed_id`; string, required)
      - format: `uuid`
    - `status` (`rssFeedPoll.response.200.result.feeds.status`; string, required)
      - one of `"workflow_created"`, `"error"`
    - `workflow_id` (`rssFeedPoll.response.200.result.feeds.workflow_id`; string, required)
    - `feed_enabled` (`rssFeedPoll.response.200.result.feeds.feed_enabled`; boolean, optional)
  - `triggered` (`rssFeedPoll.response.200.result.triggered`; number, required)
- `success` (`rssFeedPoll.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/feeds/methods/poll/index.md
