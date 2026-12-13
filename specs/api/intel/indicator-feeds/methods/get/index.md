---
title: "Get indicator feed metadata"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get indicator feed metadata

Path: API Reference › Intel › Indicator Feeds

`GET /accounts/{account_id}/intel/indicator-feeds/{feed_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/indicator-feeds/{feed_id}`

Retrieves details for a specific custom threat indicator feed.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`custom-indicator-feeds-get-indicator-feed-metadata.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `feed_id` (`custom-indicator-feeds-get-indicator-feed-metadata.path.feed_id`; integer, required) — Indicator feed ID
  - example: `12`

## Code samples

### cf CLI

```cf
cf intel indicator-feeds get <feed-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/indicator-feeds/$FEED_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const indicatorFeed = await client.intel.indicatorFeeds.get(12, {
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
indicator_feed = client.intel.indicator_feeds.get(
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
  indicatorFeed, err := client.Intel.IndicatorFeeds.Get(
    context.TODO(),
    int64(12),
    intel.IndicatorFeedGetParams{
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

Get indicator feed metadata

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_on": "2023-05-12T12:21:56.777653Z",
    "description": "user specified description 1",
    "id": 1,
    "is_attributable": false,
    "is_downloadable": false,
    "is_public": false,
    "latest_upload_status": "Complete",
    "modified_on": "2023-06-18T03:13:34.123321Z",
    "name": "user_specified_name_1",
    "provider_id": 1,
    "provider_name": "test_account"
  }
}
```

- `errors` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.errors.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.messages.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result`; object, optional)
  - example: `{"created_on":"2023-05-12T12:21:56.777653Z","description":"user specified description 1","id":1,"is_attributable":false,"is_downloadable":false,"is_public":false,"latest_upload_status":"Complete","modified_on":"2023-06-18T03:13:34.123321Z","name":"user_specified_name_1","provider_id":1,"provider_name":"test_account"}`
  - `created_on` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.created_on`; string, optional) — The date and time when the data entry was created
    - format: `date-time`
  - `description` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.description`; string, optional) — The description of the example test
  - `id` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.id`; integer, optional) — The unique identifier for the indicator feed
  - `is_attributable` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.is_attributable`; boolean, optional) — Whether the indicator feed can be attributed to a provider
  - `is_downloadable` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.is_downloadable`; boolean, optional) — Whether the indicator feed can be downloaded
  - `is_public` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.is_public`; boolean, optional) — Whether the indicator feed is exposed to customers
  - `last_upload_summary` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary`; object, optional) — Summary of indicator counts from the last successful upload to this feed. Populated by the custom-threat-feeds loader at the end of each successful load. Absent (omitted) when no upload has completed successfully or the upload errored before the summary write. Surfaces silent-failure paths so operators can see when their indicators were dropped (popularity allowlist, expired valid_until, etc.) without reading loader logs.
    - `persisted` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.persisted`; object, optional) — Net delta applied to feed indicators by this upload. Snapshot uploads emit both *_added and *_removed; delta-add emits only *_added; delta-remove emits only *_removed.
      - `domains_added` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.persisted.domains_added`; integer, optional)
      - `domains_removed` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.persisted.domains_removed`; integer, optional)
      - `ips_added` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.persisted.ips_added`; integer, optional)
      - `ips_removed` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.persisted.ips_removed`; integer, optional)
      - `urls_added` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.persisted.urls_added`; integer, optional)
      - `urls_removed` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.persisted.urls_removed`; integer, optional)
    - `skipped` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.skipped`; object, optional) — Counts of indicators that were uploaded but did not reach QuickSilver, broken down by reason.
      - `allowlisted_domains` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.skipped.allowlisted_domains`; integer, optional) — Domains filtered by the global popularity allowlist at QS provisioning time. Popular domains (bing.com, naver.com, etc.) are protected from custom-threat-feed enforcement.
      - `expired_indicators` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.skipped.expired_indicators`; integer, optional) — Indicators in the upload whose valid_until is already in the past. These are not added to QS; the expiration cron handles cleanup.
      - `invalid_indicators` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.skipped.invalid_indicators`; integer, optional) — Reserved for future use. Currently always 0 — the unifier aborts the entire upload on a single bad indicator.
    - `uploaded` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.uploaded`; object, optional) — Indicator counts from the unified file the loader received
      - `domains` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.uploaded.domains`; integer, optional) — Number of domain indicators in the upload
      - `ips` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.uploaded.ips`; integer, optional) — Number of IP indicators in the upload
      - `urls` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.last_upload_summary.uploaded.urls`; integer, optional) — Number of URL indicators in the upload
  - `latest_upload_error` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.latest_upload_error`; string, optional) — Human-readable error message describing why the latest upload failed. Populated only when `latest_upload_status` is `Error`. Returns one of a small fixed set of category-level messages (invalid domain / IP / URL entries, malformed row or header, invalid valid_until timestamp, etc.) or the generic `Upload failed` for unknown or infrastructure-level errors. Never echoes raw error text from the underlying loader. Intel accounts receive the verbatim loader/API error text (including specific offending values) instead of these category-level messages.
    - example: `"Feed contains one or more invalid domain entries. Check your feed for wildcards or other values that are not valid DNS names."`
  - `latest_upload_status` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.latest_upload_status`; string, optional) — Status of the latest snapshot uploaded
    - one of `"Mirroring"`, `"Unifying"`, `"Loading"`, `"Provisioning"`, `"Complete"`, `"Error"`
  - `modified_on` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.modified_on`; string, optional) — The date and time when the data entry was last modified
    - format: `date-time`
  - `name` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.name`; string, optional) — The name of the indicator feed
  - `provider_id` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.provider_id`; integer, optional) — The unique identifier for the provider
    - example: `1`
  - `provider_name` (`custom-indicator-feeds-get-indicator-feed-metadata.response.200.result.provider_name`; string, optional) — The provider of the indicator feed

### 4XX

Get indicator feeds response failure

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

- `errors` (`custom-indicator-feeds-get-indicator-feed-metadata.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-indicator-feeds-get-indicator-feed-metadata.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-indicator-feeds-get-indicator-feed-metadata.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-indicator-feeds-get-indicator-feed-metadata.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/indicator-feeds/methods/get/index.md
