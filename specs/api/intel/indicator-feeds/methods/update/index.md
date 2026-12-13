---
title: "Update indicator feed metadata"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update indicator feed metadata

Path: API Reference › Intel › Indicator Feeds

`PUT /accounts/{account_id}/intel/indicator-feeds/{feed_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/indicator-feeds/{feed_id}`

Revises details for a specific custom threat indicator feed.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`custom-indicator-feeds-update-indicator-feed-metadata.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `feed_id` (`custom-indicator-feeds-update-indicator-feed-metadata.path.feed_id`; integer, required) — Indicator feed ID
  - example: `12`

## Request body

_Required._

- `description` (`custom-indicator-feeds-update-indicator-feed-metadata.description`; string, optional) — The new description of the feed
  - example: `"This is an example description"`
- `is_attributable` (`custom-indicator-feeds-update-indicator-feed-metadata.is_attributable`; boolean, optional) — The new is_attributable value of the feed
  - example: `true`
- `is_downloadable` (`custom-indicator-feeds-update-indicator-feed-metadata.is_downloadable`; boolean, optional) — The new is_downloadable value of the feed
  - example: `true`
- `is_public` (`custom-indicator-feeds-update-indicator-feed-metadata.is_public`; boolean, optional) — The new is_public value of the feed
  - example: `true`
- `name` (`custom-indicator-feeds-update-indicator-feed-metadata.name`; string, optional) — The new name of the feed
  - example: `"indicator_list"`

## Example request

```json
{
  "description": "This is an example description",
  "is_attributable": true,
  "is_downloadable": true,
  "is_public": true,
  "name": "indicator_list"
}
```

## Code samples

### cf CLI

```cf
cf intel indicator-feeds update <feed-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/indicator-feeds/$FEED_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"description":"This is an example description","is_attributable":true,"is_downloadable":true,"is_public":true,"name":"indicator_list"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const indicatorFeed = await client.intel.indicatorFeeds.update(12, {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(indicatorFeed.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
indicator_feed = client.intel.indicator_feeds.update(
    feed_id=12,
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(indicator_feed.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/intel"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  indicatorFeed, err := client.Intel.IndicatorFeeds.Update(
    context.TODO(),
    int64(12),
    intel.IndicatorFeedUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", indicatorFeed.ID)
}

```

## Responses

### 200

Get update public field response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_on": "2023-05-12T12:21:56.777653Z",
    "description": "example feed description",
    "id": 1,
    "is_attributable": false,
    "is_downloadable": false,
    "is_public": false,
    "modified_on": "2023-06-18T03:13:34.123321Z",
    "name": "example_feed_1"
  }
}
```

- `errors` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.errors.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.messages.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.result`; object, optional)
  - example: `{"created_on":"2023-05-12T12:21:56.777653Z","description":"example feed description","id":1,"is_attributable":false,"is_downloadable":false,"is_public":false,"modified_on":"2023-06-18T03:13:34.123321Z","name":"example_feed_1"}`
  - `created_on` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.result.created_on`; string, optional) — The date and time when the data entry was created
    - format: `date-time`
  - `description` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.result.description`; string, optional) — The description of the example test
  - `id` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.result.id`; integer, optional) — The unique identifier for the indicator feed
  - `is_attributable` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.result.is_attributable`; boolean, optional) — Whether the indicator feed can be attributed to a provider
  - `is_downloadable` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.result.is_downloadable`; boolean, optional) — Whether the indicator feed can be downloaded
  - `is_public` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.result.is_public`; boolean, optional) — Whether the indicator feed is exposed to customers
  - `modified_on` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.result.modified_on`; string, optional) — The date and time when the data entry was last modified
    - format: `date-time`
  - `name` (`custom-indicator-feeds-update-indicator-feed-metadata.response.200.result.name`; string, optional) — The name of the indicator feed

### 4XX

Get update public field response failure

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

- `errors` (`custom-indicator-feeds-update-indicator-feed-metadata.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-indicator-feeds-update-indicator-feed-metadata.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-indicator-feeds-update-indicator-feed-metadata.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-indicator-feeds-update-indicator-feed-metadata.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/indicator-feeds/methods/update/index.md
