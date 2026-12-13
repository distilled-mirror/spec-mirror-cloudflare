---
title: "Update indicator feed data"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update indicator feed data

Path: API Reference › Intel › Indicator Feeds › Snapshots

`PUT /accounts/{account_id}/intel/indicator-feeds/{feed_id}/snapshot`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/indicator-feeds/{feed_id}/snapshot`

Revises the raw data entries in a custom threat indicator feed.

Accepts both plain and gzipped STIX2/CRDF bodies. Gzip is
detected by RFC 1952 magic bytes (`0x1f 0x8b`) and/or a `.gz`
filename suffix (case-insensitive) — either signal alone is
sufficient to trigger the gzip path; if the body is not valid
gzip, the upload fails fast. Customers are encouraged to gzip
larger uploads — the api-gateway 500 MB body cap applies to
the on-the-wire (compressed) size, so gzip lets a single
upload carry several GiB of decompressed STIX.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`custom-indicator-feeds-update-indicator-feed-data.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `feed_id` (`custom-indicator-feeds-update-indicator-feed-data.path.feed_id`; integer, required) — Indicator feed ID
  - example: `12`

## Header parameters

- `Cf-Async-Upload` (`custom-indicator-feeds-update-indicator-feed-data.header.Cf-Async-Upload`; string, optional) — Set to the literal value `1` to enqueue the upload and receive a `202` response with a polling URL. Any other value uses the legacy synchronous response.
  - one of `"1"`

## Request body (multipart/form-data)

_Required._

- `source` (`custom-indicator-feeds-update-indicator-feed-data.source`; string, optional) — The file to upload. Either a plain STIX2/CRDF body or a gzipped one (recognised by `0x1f 0x8b` magic bytes or a `.gz` filename suffix).
  - example: `"@/Users/me/test.stix2.gz"`

## Example request

```text
{
  "source": "@/Users/me/test.stix2.gz"
}
```

## Code samples

### cf CLI

```cf
cf intel indicator-feeds snapshots update <feed-id>
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const snapshot = await client.intel.indicatorFeeds.snapshots.update(12, {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(snapshot.file_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
snapshot = client.intel.indicator_feeds.snapshots.update(
    feed_id=12,
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(snapshot.file_id)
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
  snapshot, err := client.Intel.IndicatorFeeds.Snapshots.Update(
    context.TODO(),
    int64(12),
    intel.IndicatorFeedSnapshotUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", snapshot.FileID)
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
    "file_id": 1,
    "filename": "snapshot_file.unified",
    "poll_url": "/intel/indicator-feeds/12/uploads/12345",
    "status": "Unifying",
    "upload_id": 12345
  }
}
```

- `errors` (`custom-indicator-feeds-update-indicator-feed-data.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-update-indicator-feed-data.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-update-indicator-feed-data.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-update-indicator-feed-data.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-update-indicator-feed-data.response.200.errors.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-update-indicator-feed-data.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-indicator-feeds-update-indicator-feed-data.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-update-indicator-feed-data.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-update-indicator-feed-data.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-update-indicator-feed-data.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-update-indicator-feed-data.response.200.messages.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-update-indicator-feed-data.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-indicator-feeds-update-indicator-feed-data.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-indicator-feeds-update-indicator-feed-data.response.200.result`; object, optional)
  - `file_id` (`custom-indicator-feeds-update-indicator-feed-data.response.200.result.file_id`; integer, optional) — Feed id
    - example: `1`
  - `filename` (`custom-indicator-feeds-update-indicator-feed-data.response.200.result.filename`; string, optional) — Name of the file unified in our system
    - example: `"snapshot_file.unified"`
  - `poll_url` (`custom-indicator-feeds-update-indicator-feed-data.response.200.result.poll_url`; string, optional) — Account-relative polling path. Prepend `/accounts/{account_id}` using the same account identifier and API host as the upload request. The path omits the account segment because the service does not have your account identifier in this context.
    - example: `"/intel/indicator-feeds/12/uploads/12345"`
  - `status` (`custom-indicator-feeds-update-indicator-feed-data.response.200.result.status`; string, optional) — Current status of the upload at the moment the request returned. This is NOT a terminal state: the file is unified inline, but the durable loader has only accepted it, so the upload is still `Unifying`. Poll `poll_url` until the status reaches a terminal value (`Unified` or `Error`).
    - example: `"Unifying"`
  - `upload_id` (`custom-indicator-feeds-update-indicator-feed-data.response.200.result.upload_id`; integer, optional) — Identifier of the upload row, for polling this upload to a terminal state via `poll_url`.
    - format: `int64` · example: `12345`

### 202

Upload accepted for asynchronous processing

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "poll_url": "/intel/indicator-feeds/12/uploads/12345",
    "status": "Queued",
    "upload_id": 0
  }
}
```

- `errors` (`custom-indicator-feeds-update-indicator-feed-data.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-update-indicator-feed-data.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-update-indicator-feed-data.response.202.errors.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-update-indicator-feed-data.response.202.errors.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-update-indicator-feed-data.response.202.errors.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-update-indicator-feed-data.response.202.errors.source.pointer`; string, optional)
- `messages` (`custom-indicator-feeds-update-indicator-feed-data.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-update-indicator-feed-data.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-update-indicator-feed-data.response.202.messages.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-update-indicator-feed-data.response.202.messages.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-update-indicator-feed-data.response.202.messages.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-update-indicator-feed-data.response.202.messages.source.pointer`; string, optional)
- `success` (`custom-indicator-feeds-update-indicator-feed-data.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-indicator-feeds-update-indicator-feed-data.response.202.result`; object, optional)
  - `poll_url` (`custom-indicator-feeds-update-indicator-feed-data.response.202.result.poll_url`; string, required) — Account-relative polling path. Prepend `/accounts/{account_id}` using the same account identifier and API host as the upload request. The path omits the account segment because the service does not have your account identifier in this context.
    - example: `"/intel/indicator-feeds/12/uploads/12345"`
  - `status` (`custom-indicator-feeds-update-indicator-feed-data.response.202.result.status`; string, required)
    - example: `"Queued"`
  - `upload_id` (`custom-indicator-feeds-update-indicator-feed-data.response.202.result.upload_id`; integer, required)
    - format: `int64`

### 413

Decompressed upload exceeds the maximum allowed size. The
server caps the decompressed body at a configured limit
(default 6 GiB) as a gzip-bomb defence; this response is
returned before any feed state changes. Resubmit a smaller
(or non-pathologically-compressed) body.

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

- `errors` (`custom-indicator-feeds-update-indicator-feed-data.response.413.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-indicator-feeds-update-indicator-feed-data.response.413.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-indicator-feeds-update-indicator-feed-data.response.413.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-indicator-feeds-update-indicator-feed-data.response.413.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`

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

- `errors` (`custom-indicator-feeds-update-indicator-feed-data.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-indicator-feeds-update-indicator-feed-data.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-indicator-feeds-update-indicator-feed-data.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-indicator-feeds-update-indicator-feed-data.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/indicator-feeds/snapshots/methods/update/index.md
