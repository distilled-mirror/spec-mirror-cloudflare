---
title: "Get Threat Signals feed XML"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Threat Signals feed XML

Path: API Reference › Cloudforce One › Threat Signals › Feeds

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds/{feed_id}/raw`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds/{feed_id}/raw`

Retrieves the feed document fetched by the most recent poll as text/plain by default or application/xml when format is xml.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssFeedRawGet.path.account_id`; string, required)
- `feed_id` (`rssFeedRawGet.path.feed_id`; string, required) — UUID of the Threat Signals feed
  - format: `uuid`

## Query parameters

- `format` (`rssFeedRawGet.query.format`; string, optional) — Response format. Use xml for application/xml; omit it for the default text/plain response.
  - one of `"xml"`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals feeds get-raw <feed-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/feeds/$FEED_ID/raw \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const raw = await client.cloudforceOne.threatSignals.feeds.raw.get(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(raw);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
raw = client.cloudforce_one.threat_signals.feeds.raw.get(
    feed_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(raw)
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
  raw, err := client.CloudforceOne.ThreatSignals.Feeds.Raw.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    cloudforce_one.ThreatSignalFeedRawGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", raw)
}

```

## Responses

### 200

Threat Signals response.

#### Body (text/plain)

Type: `string`

##### Example

```text
string
```

#### Body (application/xml)

Type: `string`

##### Example

```text
string
```

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/feeds/methods/get-raw/index.md
